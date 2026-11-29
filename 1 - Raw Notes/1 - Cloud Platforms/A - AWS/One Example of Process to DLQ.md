takeaways:
1. exponential retry strategy
2. if retry failed, then push to dlq topic.
3. dlq_produer.flush() to **wait** all messages have been delivered and executed the callback. if succ, delivery list is added None.
	1. need to check the callback result, to **make sure** if all the messages have been delivered successfully.
4. consumer.commit() returns the list of TopicPartition, which include topic, partition, offset and error.
5. the try...except...else pattern and for loop ...else patterh
	1. try...except...else, the else will be executed when the except does not catch error.
	2. for loop ...else, the else will be executed when the for loop has been completed but no break return.
```python
import logging
import time

log = logging.getLogger(__name__)


def commit_source_offset(consumer, msg):
    # Commit this source partition at msg.offset() + 1.
    results = consumer.commit(
        message=msg,
        asynchronous=False,
    )

    if not results:
        raise RuntimeError("Source offset commit was not confirmed")

    for partition in results:
        if partition.error is not None:
            raise RuntimeError(
                f"Source offset commit failed: {partition.error}"
            )


def publish_to_dlq(dlq_producer, msg, last_error, timeout=10.0):
    delivery = []

    def on_delivery(error, delivered_msg):
        # None means the broker confirmed delivery.
        delivery.append(error)

    dlq_producer.produce(
        "jobs.dlq",
        key=msg.key(),
        value=msg.value(),
        headers=list(msg.headers() or []) + [
            ("dlq-source-topic", msg.topic().encode()),
            ("dlq-source-partition", str(msg.partition()).encode()),
            ("dlq-source-offset", str(msg.offset()).encode()),
            ("dlq-error-type", type(last_error).__name__.encode()),
        ],
        on_delivery=on_delivery,
    )

    # Wait for delivery and execute delivery callbacks.
    remaining = dlq_producer.flush(timeout=timeout)

    if remaining != 0 or not delivery:
        raise TimeoutError("DLQ delivery was not confirmed")

    # An empty producer queue does not necessarily mean success.
    if delivery[0] is not None:
        raise RuntimeError(f"DLQ delivery failed: {delivery[0]}")


def process_with_dlq(consumer, dlq_producer, msg, handle):
    last_error = None

    # Initial attempt + up to 3 retries.
    for attempt in range(4):
        try:
            # Must return only after the PostgreSQL transaction commits.
            handle(msg)

        except Exception as error:
            last_error = error
            log.warning(
                "Processing attempt %d/4 failed: %s",
                attempt + 1,
                error,
            )

            if attempt < 3:
                time.sleep(2 ** attempt)  # 1, 2, then 4 seconds

        else: # the else is the except's else, either catch in expction or break in the else
            # Processing succeeded. Leave the retry loop.
            break

    else:
		# if for loop finished execution, but does not return break, then execute else condition.    
        # Python's for/else executes only if the loop had no break:
        # all four processing attempts failed.
        publish_to_dlq(dlq_producer, msg, last_error)

    # Reached only after:
    #   1. PostgreSQL processing succeeded, OR
    #   2. DLQ delivery was confirmed.
    #
    # Commit errors propagate OUTWARD. They do not retry handle().
    commit_source_offset(consumer, msg)


def consume_forever(consumer, dlq_producer, handle, topic="jobs"):
    try:
        consumer.subscribe([topic])

        while True:
            msg = consumer.poll(timeout=1.0)

            if msg is None:
                continue

            if msg.error():
                raise RuntimeError(f"Kafka poll error: {msg.error()}")

            # If DLQ delivery or offset commit fails, the exception
            # exits this loop. We do NOT continue to the next record.
            process_with_dlq(
                consumer,
                dlq_producer,
                msg,
                handle,
            )

    finally:
        # No final blanket commit.
        # Automatic commits must be disabled.
        consumer.close()


# Use your existing clients and PostgreSQL handler:
# consume_forever(consumer, dlq_producer, handle, topic="jobs")
```