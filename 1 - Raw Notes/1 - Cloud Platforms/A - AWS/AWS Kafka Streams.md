# Kafka Streams 與即時串流處理（Amazon MSK）

新增／核對日期：2026-11-29。相關基礎筆記：[[AWS Kafka]]。

> **先分清名稱：Amazon MSK 是 AWS 託管的 Kafka；Kafka Streams 是 Java／Scala 使用的串流處理 client library。Python 可以持續消費 MSK 並即時處理資料，但下面的 Python 程式不是官方 Kafka Streams API。** [S1][S2]

## 1. 這幾個名稱有什麼不同？

| 名稱 | 負責什麼 | 應用程式在哪裡執行？ |
| --- | --- | --- |
| Apache Kafka／Amazon MSK | 保存 topic 的 partition logs，供 producer／consumer 寫入與讀取 | MSK 管理 Kafka broker；業務處理程式不會自動在 broker 裡執行 |
| Kafka Streams API | 在程式內定義 filter、map、join、aggregation、window 與 state store 等串流邏輯 | Java／Scala 應用程式，可部署到 ECS、EKS、EC2 等；不是一個叫「AWS Kafka Streams」的獨立託管處理服務 |
| Python `confluent-kafka` | 透過 Kafka protocol consume／produce；自己撰寫轉換與錯誤處理 | Python worker，例如 ECS／EKS／EC2 上的長時間執行程式 |
| Amazon Managed Service for Apache Flink | 執行 Flink 串流應用，適合有狀態的視窗、join、event-time 等處理 | AWS 託管的 Flink runtime；支援 Python／PyFlink，能將 MSK 作為來源或目的地 |
| Amazon Kinesis Data Streams | AWS 的另一個串流資料服務，不是 Kafka topic／broker | 有自己的 API、shard 與 client；不能把 Kinesis 範例直接當 Kafka consumer 使用 |

`boto3.client("kafka")` 主要操作 MSK 的管理 API，例如取得 bootstrap brokers；不是用來逐筆 `poll()` Kafka 訊息。本文資料讀寫使用 `confluent-kafka`。[S3][S4]

## 2. 「持續消費 stream」到底是什麼？

串流是會持續新增資料、沒有預先確定結尾的事件序列。Consumer 是一個長時間執行的程式，不是讀完目前的清單就退出。

- `subscribe()`：宣告要消費的 topic，並透過 group 協調取得 partition assignment。
- `while` 迴圈內的 `poll()`：不斷取得後續資料。
- `poll(1.0)`：最多等一秒；有訊息時可以更早返回，**不是每秒只能讀一筆**。
- `None`：這次等待沒有拿到資料，不代表 stream 結束。
- 處理完成後記錄進度；重啟時依有效的 committed offsets 恢復。

在這個 Python client 中，`poll()` 回傳一筆 `Message` 或 `None`；`consume(num_messages=..., timeout=...)` 可以回傳一批 `Message`。底層網路抓取本來就可能批量進行。逐筆應用程式迴圈仍然可以是 real-time stream processing；「streaming」不等於一定要使用 WebSocket／HTTP streaming，也不等於一定要開多個 threads。[S4]

**例子：** 一張訂單建立後，consumer 隨即檢查金額，將大額訂單轉成新事件寫入另一個 topic，而不是等到每天凌晨跑批次作業。實際延遲仍受網路、積壓與處理速度影響，不是硬即時保證。

## 3. 真正的 Kafka Streams API 長什麼樣？

以下是 **Java Kafka Streams DSL 的 topology 片段**，不是完整可執行專案。它假設輸入是文字：去掉空值／空白記錄，再移除頭尾空白，寫入另一個 topic。[S1]

```java
// Imports: StreamsBuilder, Consumed, Produced, Serdes from Kafka Streams.
StreamsBuilder builder = new StreamsBuilder();

builder.<String, String>stream(
        "text.raw", Consumed.with(Serdes.String(), Serdes.String()))
    .filter((key, value) -> value != null && !value.isBlank())
    .mapValues(value -> value.trim())
    .to("text.cleaned", Produced.with(Serdes.String(), Serdes.String()));
```

完整 Java 應用還需要 `kafka-streams` dependency、`KafkaStreams` 啟動／關閉、`application.id`、bootstrap servers 與 MSK 的認證設定。`application.id` 用來識別 Streams 應用及其相關 group／內部資源；不要任意改成每次啟動都不同的值。

Kafka Streams 的 `groupByKey()`／`aggregate()`／`count()`／windowing 等功能，不只是語法方便，也涉及 partitioning、可恢復狀態與 changelog。Python 裡放一個累計數字的 `dict`，並不會自動獲得相同的故障恢復能力。若主要使用 Python，且需要可靠的有狀態視窗計算，可評估 PyFlink；它與官方 Kafka Streams 是不同框架。[S1][S2]

## 4. Python 範例的目標與準備條件

我們要做一個 **consume → validate → filter → transform → produce → commit** 的長時間執行 worker。

| 項目 | 本範例的明確契約 |
| --- | --- |
| Input topic | `orders.events`，JSON `order.created` 事件 |
| 金額 | 全部為 USD，`amount_cents` 是非負整數，不使用浮點金額 |
| Filter | 金額低於 10,000 cents（USD 100）的訂單不輸出；這是刻意的業務規則 |
| Output topic | `orders.high-value`，JSON `order.high_value` 事件 |
| 運行方式 | 單一 consumer loop，逐筆處理；沒有 worker pool |
| 進度 | 輸出已確認，或輸入按規則被過濾後，才提交該筆輸入進度 |
| 錯誤 | 解析、驗證、發送或提交失敗就明確報錯退出，不吞錯繼續跳過 |
| 保證 | **At-least-once；可能重放／重複，不是端到端 exactly-once** |

### AWS 連線檢查

1. 已有 MSK cluster，啟用 IAM authentication；本文不會建立 AWS 資源。
2. 兩個 topics 預先建立，配置適當 partitions、replication、retention 與 durability。不要依賴自動建立 topic。
3. 執行機器能透過適當 VPC／路由／安全群組連到 **所有 advertised brokers**。僅能連 bootstrap host 不代表所有 broker 都能連；IAM 權限也不會自動打通網路。
4. 使用該 cluster／認證方式實際提供的 IAM bootstrap string。私有 IAM 連線常見 port 是 9098；不要硬把 SCRAM／TLS 的 bootstrap string 改 port 當作 IAM 設定。
5. 使用正常的 AWS credential chain。正式環境使用 ECS task role、EKS workload role 或 EC2 instance role；不要把 access key 寫進程式。[S5][S6]

IAM data-plane 權限需依 cluster／topic／group ARN 範圍設定：consumer 包含 `Connect`、`DescribeTopic`、`ReadData`、`DescribeGroup`、`AlterGroup`；此範例的 idempotent producer 還需要 output topic 的 `DescribeTopic`／`WriteData` 及對應 `WriteDataIdempotently` 等權限。這些是 `kafka-cluster:*` action 名稱，不是只有 MSK 管理用的 `kafka:*` 權限就能讀寫資料。請按官方的必要相依權限與資源類型授權，不要直接授予所有權限。[S7]

### 安裝與環境變數

建議在獨立 virtual environment 安裝：

```bash
python -m pip install confluent-kafka aws-msk-iam-sasl-signer-python

export AWS_REGION="us-east-1"                 # 改成你的 cluster region
export MSK_CLUSTER_ARN="your-existing-msk-cluster-arn"
export INPUT_TOPIC="orders.events"
export OUTPUT_TOPIC="orders.high-value"
export GROUP_ID="high-value-orders-v1"

# 唯讀查詢；呼叫身分需有 kafka:GetBootstrapBrokers 權限。
export MSK_BOOTSTRAP="$(aws kafka get-bootstrap-brokers \
  --region "$AWS_REGION" \
  --cluster-arn "$MSK_CLUSTER_ARN" \
  --query 'BootstrapBrokerStringSaslIam' --output text)"
```

確認 `MSK_BOOTSTRAP` 是有效的 broker 清單，不是空字串或 `None`。如果你採用別的連線模式，必須取得該模式對應的 bootstrap 欄位，並確認網路與 cluster policy，而不是照抄以上欄位。[S3]

## 5. 完整 Python：持續處理並轉發資料

將以下程式存成 `msk_stream_processor.py`。這是應用程式層的 Python consumer／producer，**不是把 Java Kafka Streams API 翻成 Python**。

```python
"""MSK IAM example: continuously filter orders and publish high-value events.

This is a sequential, at-least-once example, NOT the Java Kafka Streams API.
"""

import json
import logging
import os
import signal
import socket
import threading

LOG = logging.getLogger("msk-stream")


def iam_token(_oauth_config):
    from aws_msk_iam_sasl_signer import MSKAuthTokenProvider

    token, expires_ms = MSKAuthTokenProvider.generate_auth_token(os.environ["AWS_REGION"])
    # The AWS signer returns milliseconds; confluent-kafka expects seconds.
    return token, expires_ms / 1000.0


def build_clients():
    from confluent_kafka import Consumer, Producer

    # Credentials come from the normal AWS credential chain, not source code.
    security = {
        "bootstrap.servers": os.environ["MSK_BOOTSTRAP"],
        "security.protocol": "SASL_SSL",
        "sasl.mechanism": "OAUTHBEARER",
        "oauth_cb": iam_token,
        "socket.timeout.ms": 10000,
    }
    client_id = f"high-value-orders-{socket.gethostname()}-{os.getpid()}"
    producer = Producer({
        **security,
        "client.id": client_id + "-producer",
        "enable.idempotence": True,
        "acks": "all",
        "delivery.timeout.ms": 10000,
    })
    consumer = Consumer({
        **security,
        "client.id": client_id + "-consumer",
        "group.id": os.environ.get("GROUP_ID", "high-value-orders-v1"),
        "auto.offset.reset": "earliest",
        "enable.auto.commit": False,
        "enable.auto.offset.store": False,
        "isolation.level": "read_committed",
        "max.poll.interval.ms": 300000,
    })
    return consumer, producer


def transform(raw):
    event = json.loads(raw)
    if not isinstance(event, dict) or event.get("event_type") != "order.created":
        raise ValueError("Expected an order.created JSON object")
    for name in ("event_id", "tenant_id", "order_id"):
        if not isinstance(event.get(name), str) or not event[name].strip():
            raise ValueError(f"Missing or invalid {name}")
    amount = event.get("amount_cents")
    if type(amount) is not int or amount < 0:
        raise ValueError("amount_cents must be a non-negative integer")
    # This is the explicit business filter: only orders >= $100 are forwarded.
    # A deliberately filtered record is successfully processed, not an error.
    if amount < 10000:
        return None
    return {
        "event_id": event["event_id"],  # Stable across reprocessing/restarts.
        "event_type": "order.high_value",
        "tenant_id": event["tenant_id"],
        "order_id": event["order_id"],
        "amount_cents": amount,
        "currency": "USD",  # This example's input contract is USD only.
    }


def publish_confirmed(producer, output_topic, event):
    delivery = {"called": False, "error": None}

    def on_delivery(error, _message):
        delivery.update(called=True, error=error)

    # Keep the original business key for partitioning; do not use a random key.
    key = json.dumps([event["tenant_id"], event["order_id"]], separators=(",", ":"))
    producer.produce(
        output_topic,
        key=key.encode("utf-8"),
        value=json.dumps(event, separators=(",", ":")).encode("utf-8"),
        on_delivery=on_delivery,
    )
    # produce() only enqueues locally. flush() services callbacks and waits.
    pending = producer.flush(15)
    if pending != 0 or not delivery["called"]:
        raise RuntimeError("Output delivery unconfirmed; input offset NOT committed")
    if delivery["error"] is not None:
        raise RuntimeError(f"Output delivery failed: {delivery['error']}")


def process_one(consumer, producer, message, output_topic):
    event = transform(message.value())
    if event is not None:
        publish_confirmed(producer, output_topic, event)
    # Only now save progress for THIS message's partition: offset + 1.
    committed = consumer.commit(message=message, asynchronous=False)
    if not committed or any(partition.error is not None for partition in committed):
        raise RuntimeError(f"Input offset commit failed or unconfirmed: {committed}")
    return "published" if event is not None else "filtered"


def consume_forever(consumer, producer, input_topic, output_topic, stop):
    try:
        if input_topic == output_topic:
            raise ValueError("Input and output topics must differ to avoid a feedback loop")
        consumer.subscribe([input_topic])
        while not stop.is_set():
            # Wait UP TO one second; return promptly when a record is ready.
            message = consumer.poll(1.0)
            if message is None:
                continue  # No data now does not mean the stream is finished.
            if message.error():
                raise RuntimeError(f"Consumer error: {message.error()}")
            outcome = process_one(consumer, producer, message, output_topic)
            LOG.info("%s topic=%s partition=%s offset=%s",
                     outcome, message.topic(), message.partition(), message.offset())
            # No worker pool: a failed record stops this process before later work.
    finally:
        # With auto-commit disabled, close() does not commit unfinished work.
        consumer.close()


def main():
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
    os.environ["AWS_REGION"]  # Fail early if the region is missing.
    input_topic = os.environ.get("INPUT_TOPIC", "orders.events")
    output_topic = os.environ.get("OUTPUT_TOPIC", "orders.high-value")
    if input_topic == output_topic:
        raise ValueError("Input and output topics must differ")
    stop = threading.Event()
    for signum in (signal.SIGINT, signal.SIGTERM):
        signal.signal(signum, lambda _signal, _frame: stop.set())
    consumer, producer = build_clients()
    # Exceptions deliberately propagate: fail visibly instead of skipping data.
    consume_forever(consumer, producer, input_topic, output_topic, stop)


if __name__ == "__main__":
    main()
```

執行：

```bash
python msk_stream_processor.py
```

程式會持續等待新訊息；Ctrl+C／SIGTERM 會要求在目前處理步驟完成後停止。每筆處理可能等待發送／提交完成，因此不是立即中斷所有網路操作。發生未處理的例外會以失敗狀態退出，正式部署需要監控、告警與受控的重啟／重試政策。

### 用什麼輸入測試？

用你既有的 producer 將下面的 JSON 分別寫入 `orders.events`；必須符合本節契約，不能直接使用另一份 producer 的不同 payload schema。

```json
{"event_id":"demo-small-1","event_type":"order.created","tenant_id":"tenant-a","order_id":"order-small-1","amount_cents":5000}
```

```json
{"event_id":"demo-large-1","event_type":"order.created","tenant_id":"tenant-a","order_id":"order-large-1","amount_cents":15000}
```

預期：小額記錄顯示 `filtered`、不出現在 output topic；大額記錄顯示 `published`，output topic 可讀到：

```json
{"event_id":"demo-large-1","event_type":"order.high_value","tenant_id":"tenant-a","order_id":"order-large-1","amount_cents":15000,"currency":"USD"}
```

輸出的 Kafka key 是 `['tenant-a', 'order-large-1']` 這兩個字串的 JSON 陣列編碼，用來保留明確的租戶／訂單分區鍵。重送同一個 logical input event 應保留相同 `event_id`；重跑測試並再次送相同 JSON，可能產生重複的業務事件，不能把它當 producer idempotence 會跨應用重啟去重。

## 6. 每筆資料如何走過這個程式？

```mermaid
sequenceDiagram
    participant I as MSK input topic
    participant W as Python worker
    participant O as MSK output topic
    participant G as Group offset store
    loop 持續執行
        W->>I: poll()
        I-->>W: 下一筆 record 或暫時沒有資料
        alt 有合法的大額訂單
            W->>W: 驗證與轉換
            W->>O: produce()
            O-->>W: delivery callback 確認
            W->>G: commit 輸入 offset + 1
        else 合法但小於門檻
            W->>G: 規則過濾完成後 commit
        else 處理或輸出失敗
            W->>W: 報錯退出，不提交失敗記錄
        end
    end
```

各個函式的責任：

- `iam_token()`：在 client 要求時取得 IAM token；注意 expiry 從 milliseconds 轉成 seconds。[S6]
- `build_clients()`：建立 consumer／producer 的連線與進度設定。
- `transform()`：資料驗證、過濾與轉換；不接觸 Kafka，容易單獨測試。
- `publish_confirmed()`：發送並等待 delivery callback；**`produce()` 返回不代表已寫入 broker**。[S4]
- `process_one()`：將「處理成功」與「提交這一筆進度」的順序固定下來。
- `consume_forever()`：持續讀取、錯誤傳出與 consumer cleanup。

## 7. 這與 consumer group／broadcast 有什麼關係？

本節使用一般的 partition-assigned consumer group，不是較新的 share-group 模型。

| 執行方式 | 會發生什麼？ |
| --- | --- |
| 同一個 `GROUP_ID`，啟動兩份 worker，input 有多個 partitions | 兩個 consumer 分攤 partition assignments；不是每一筆訊息輪流分配，也不保證處理負載完全相等 |
| 同一個 `GROUP_ID`，input 只有一個 partition | 穩定 assignment 下只有其中一個 consumer 負責該 partition，另一個沒有該 partition 的工作；不代表不能建立 group |
| 不同服務使用不同 `GROUP_ID` | 各 group 有獨立進度，可各自讀取同一份 retained records；是多個獨立讀者，不是每讀一次就把訊息刪掉 |

同一個業務處理服務的 replicas 通常共用 group。不同用途的服務若都需要完整事件流，通常用不同 group。**不要只為了啟動第二個 replica 就隨機生成新 group ID**，否則可能把整份 retained input 又處理一次。[S8]

若你為了實驗把相同轉發程式以兩個不同 group 同時啟動，兩個 group 都會寫入同一個 output topic，因此可能得到兩份輸出。這不是 Kafka 的 group 分攤失效，而是你選擇了兩套獨立處理進度。

## 8. Offset、失敗與保證：哪些事情不能混在一起？

| 失敗位置 | 本程式的動作 | 恢復時要注意什麼？ |
| --- | --- | --- |
| JSON／schema 不合法 | 報錯退出，不提交該筆 | 重啟可能再次卡在同一筆；需修復、隔離或可靠的 DLQ 政策，不是無限重啟就會好 |
| 輸出 enqueue／delivery 失敗或結果不明 | 不提交輸入，報錯退出 | 原輸入可能重放；結果不明也可能代表 output 已存在 |
| Output 已確認，但 input commit 失敗／程序崩潰 | 報錯；不再處理後續記錄 | Output 可能已存在，重啟重放後會再次輸出 |
| 按業務規則過濾小額訂單 | 正常提交，不發 output | 這是已完成的處理結果，不是遺失 |
| Group rebalance 導致提交失敗 | 當作失敗退出 | 另一個 consumer 可能接手；仍需容忍重放／重複 |

`consumer.commit(message=message, asynchronous=False)` 提交的是該 topic-partition 的 `message.offset() + 1`。例如順序處理 P0 的 100 成功後保存 101；若下一筆 101 失敗，本範例不會接著處理 102，也不會把提交位置越過它。Consumer 可以負責多個 partitions，各自有各自的 offset。[S4]

**重要區分：** `poll()` 的目前讀取位置、group 的 committed offset、output 是否已寫入，是三種不同狀態。只把 committed offset 保留在 101，並不會讓持續運行的 consumer 自動倒退讀取；本範例遇到未處理失敗會退出，重啟後依 group 的有效提交位置恢復。`auto.offset.reset="earliest"` 只處理沒有有效 committed offset 的情況，不是每次重啟都從最早資料讀起。[S4][S8]

本範例的 producer idempotence 保護 client 的特定發送重試，**不會把「輸出事件」與「輸入 offset」變成同一個原子交易**。下游若要避免重複業務效果，可按 `(tenant_id, event_type, event_id)` 等契約做原子去重＋業務更新。

若要讓 Kafka-to-Kafka 的輸出與輸入進度原子提交，需要 Kafka transactions／Kafka Streams 的適當 processing guarantee，並使用 `read_committed` 等配套。單加 `enable.idempotence=True` 不夠。本程式雖對輸入設定 `read_committed`，自己的輸出仍不是 transactional pipeline；若下游改寫 PostgreSQL 或呼叫付款 API，Kafka transactions 也不會自動涵蓋這些外部系統。[S1][S4]

## 9. 這份範例的限制與驗證

為了讓進度與失敗路徑清楚，本程式刻意每筆等待 output 確認並同步提交，吞吐量不會是最高；它不是效能 benchmark 或完整 production framework。

- 要提高吞吐量，先考慮增加 partitions 與同 group 的 replicas；有狀態或有順序要求時，要先確認 key／partition 的設計。
- 要做 batch／worker pool，必須追蹤每個 partition 已完成的前綴，處理 backpressure、rebalance 與 in-flight 任務。不能直接對最後讀到的 offset 提交。
- 大型 replay／poison records 需有持久化處理政策；把資料送 DLQ 與提交原進度之間也有失敗窗口。
- 持續觀察 lag、處理時間、delivery／commit failures 與重啟率，確保處理週期不超出 `max.poll.interval.ms`。
- 調整 TLS、IAM、topic policy、retention、`min.insync.replicas` 等必須配合真實 cluster；範例不能替代環境驗證。

驗證紀錄：本段 Python 已以 fake consumer／producer 做 **14 個離線 unit tests**，涵蓋過濾門檻、無效輸入、output 確認先於 input commit、發送失敗／未確認不提交、失敗後不處理後續記錄、提交失敗、空 poll 繼續等待、cleanup、穩定事件 ID、IAM token expiry 單位與 client configuration。

**未做的事：** 沒有連到真實 MSK、沒有部署或建立 AWS 資源、沒有驗證真實 IAM／VPC／broker failover，也沒有做吞吐量測試。測試使用替身，不表示已完成真實 Kafka client 的整合測試。

## 10. 官方參考資料

- [S1: Apache Kafka Streams — Core Concepts](https://kafka.apache.org/44/streams/core-concepts/)
- [S2: AWS Managed Service for Apache Flink — FAQ](https://aws.amazon.com/managed-service-apache-flink/faqs/)
- [S3: AWS CLI — get-bootstrap-brokers](https://docs.aws.amazon.com/cli/latest/reference/kafka/get-bootstrap-brokers.html)
- [S4: Confluent Python API — Consumer／Producer／transactions](https://docs.confluent.io/platform/current/clients/confluent-kafka-python/html/index.html)
- [S5: MSK — Configure clients for IAM access control](https://docs.aws.amazon.com/msk/latest/developerguide/configure-clients-for-iam-access-control.html)
- [S6: AWS MSK IAM SASL Signer for Python](https://github.com/aws/aws-msk-iam-sasl-signer-python)
- [S7: MSK — Common client authorization use cases](https://docs.aws.amazon.com/msk/latest/developerguide/iam-access-control-use-cases.html)
- [S8: Confluent Python client overview](https://docs.confluent.io/kafka-clients/python/current/overview.html)
- [Apache Kafka Streams — Quick Start](https://kafka.apache.org/documentation/streams/quickstart/)

上述版本化的 Kafka 文件只作 API／概念參考，不代表你的 MSK cluster 支援相同 broker version 或所有新功能；以實際 cluster 與 client 的相容性為準。
