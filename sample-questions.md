# CCDAK Sample Questions with Answers

20 worked practice questions for the **Confluent Certified Developer for Apache Kafka (CCDAK)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [CCDAK practice questions](https://www.savemycert.com/practice/confluent-certified-developer-for-apache-kafka/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide) on SaveMyCert.

## Question 1

*Apache Kafka Fundamentals*

**A developer new to Kafka is designing an orders topic. Which statement describes how Kafka stores the records written to a topic?** Choose one.

- **a.** Each partition of the topic is an ordered, append-only log of records
- **b.** Each broker keeps one shared queue that holds records for every topic
- **c.** Each consumer group keeps its own private copy of the topic's records
- **d.** Each record is stored as a row that later writes can update in place

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A topic is split into partitions, and each partition is an append-only log: new records are added at the end and existing ones are never changed in place.
- **b** ❌ Brokers host partitions of many topics, but each partition is its own log; there is no single shared queue per broker.
- **c** ❌ Consumer groups share the same stored records and only track their own offsets; data is not copied per group.
- **d** ❌ Kafka records are immutable once written; a later write appends a new record rather than updating an old one.

**The concept.** A Kafka topic is divided into partitions, and each partition is an ordered, immutable, append-only log.

**Why this is correct.** Partitions are the storage and parallelism unit of a topic. Producers append to the end of a partition's log, every record gets the next offset in that partition, and records are never modified. Consumers read the same log independently and only track positions, so groups do not get private copies and there is no broker-wide queue.

**How to reason it out**

1. Recall that a topic is a logical name over one or more partitions.
2. Each partition is a log: records are appended at the end.
3. Written records are immutable; readers track offsets rather than removing data.

> **Exam tip:** Topic = partitions; partition = append-only log of immutable records.

</details>

📖 Learn this topic: [Kafka Topics, Partitions, Offsets and Ordering for CCDAK: Keys, Partitioners and Ordering Guarantees](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-topics-partitions-offsets-ordering/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 2

*Apache Kafka Fundamentals*

**An order service wrote a record with key order-881 and the wrong delivery address to an orders topic. Downstream consumers must end up acting on the corrected address, and the team wants to use standard Kafka client APIs only. What should the service do?** Choose one.

- **a.** Seek to order-881's offset and overwrite it before consumers read it
- **b.** Delete records before that offset, then produce the fix into the same offset
- **c.** Use the Admin API to rewrite the value of the record at its current offset
- **d.** Produce a new correction record with key order-881 after the original

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Seek only moves a consumer's read position; nothing can write into an existing offset, and the broker assigns every new offset.
- **b** ❌ deleteRecords only moves the log start offset forward; offsets are never reused, so a new record can never take an old offset.
- **c** ❌ The Admin API has no operation that edits a stored record; records cannot be changed after they are appended.
- **d** ✅ Records are immutable, so the fix is a new event; keeping key order-881 puts it in the same partition after the original, so consumers see it later in order.

**The concept.** Kafka records are immutable: a change is expressed by appending a new record, not by editing an old one.

**Why this is correct.** Nothing in the Kafka APIs edits a stored record. The correct pattern is to publish a correcting event with the same key: the default partitioner sends it to the same partition, where it lands after the original, so consumers process the original and then the correction in order. Deleting records only advances the log start, and producers never pick offsets.

**How to reason it out**

1. Recall that appended records are never modified.
2. Rule out any option that edits or overwrites an existing offset.
3. Keep the same key so the correction follows the original in the same partition.

> **Exam tip:** You never edit a Kafka record; you append a new event with the same key.

</details>

📖 Learn this topic: [Kafka Topics, Partitions, Offsets and Ordering for CCDAK: Keys, Partitioners and Ordering Guarantees](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-topics-partitions-offsets-ordering/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 3

*Apache Kafka Fundamentals*

**A Java producer sends a record to partition 0 of the orders topic, which has a replication factor of 3. The three replicas sit on brokers 1, 2 and 3, and broker 2 currently leads partition 0. Which broker receives and appends the produce request first?** Choose one.

- **a.** Whichever of brokers 1, 2 and 3 it reaches first
- **b.** Broker 1, the first replica in the assignment list
- **c.** Broker 2, the current leader of partition 0
- **d.** The active controller, which forwards it to broker 2

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Followers do not accept produce requests; a follower answers with NOT_LEADER_OR_FOLLOWER and the client refreshes its metadata.
- **b** ❌ The first replica in the list is the preferred leader, but writes go to whichever replica leads right now, which is broker 2.
- **c** ✅ All writes for a partition go to its leader; the followers then copy the records by fetching from the leader.
- **d** ❌ Controllers manage metadata and leader election; they never sit in the data path between producers and partitions.

**The concept.** Every partition has exactly one leader replica at a time; producers write only to it.

**Why this is correct.** Kafka replicates per partition with one leader and zero or more followers. The producer looks up the leader in its cluster metadata and sends the batch straight to that broker, which appends it to its log. Followers then fetch from the leader to stay in sync. The first replica in the assignment is only the preferred leader, and the controller is not in the data path.

**How to reason it out**

1. Identify which broker leads the partition right now.
2. Recall that only the leader accepts produce requests.
3. Remember that followers replicate by fetching from the leader.
4. Rule out the controller: it handles metadata, not records.

> **Exam tip:** Writes go to the partition leader; followers pull copies from it.

</details>

📖 Learn this topic: [Kafka Replication, Retention and Log Compaction for CCDAK: ISR, acks, Leaders and Cleanup Policies](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-replication-retention-log-compaction/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 4

*Apache Kafka Fundamentals*

**A payments team is writing a new producer. The brokers accept username and password logins, and the security policy says every byte between the producer and the brokers must be encrypted on the network. Which client setting meets both requirements?** Choose one.

- **a.** security.protocol=SASL_PLAINTEXT
- **b.** security.protocol=PLAINTEXT
- **c.** security.protocol=SSL
- **d.** security.protocol=SASL_SSL

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ SASL_PLAINTEXT authenticates the client with SASL, but the connection itself is not encrypted, so records cross the network in clear text.
- **b** ❌ PLAINTEXT is the default: no encryption and no authentication. It meets neither requirement.
- **c** ❌ SSL encrypts the connection, but the client can only prove its identity with a certificate (mutual TLS), not with a username and password.
- **d** ✅ Correct. SASL_SSL runs SASL authentication (for example PLAIN or SCRAM with a username and password) inside a TLS-encrypted connection.

**The concept.** security.protocol picks two independent things: whether the connection uses TLS and whether the client authenticates with SASL.

**Why this is correct.** The four values combine two choices. SSL means TLS encryption; SASL means a SASL login such as PLAIN or SCRAM with a username and password. Only SASL_SSL gives both. SASL_PLAINTEXT authenticates but sends data unencrypted, SSL encrypts but authenticates (if at all) with certificates, and PLAINTEXT does neither.

**How to reason it out**

1. Read the two requirements: password login and network encryption.
2. Map password login to SASL and encryption to SSL (TLS).
3. Pick the value that contains both parts: SASL_SSL.

> **Exam tip:** SASL = how the client logs in; SSL = whether the wire is encrypted. SASL_SSL gives both.

</details>

📖 Learn this topic: [Connecting to a Secured Kafka Cluster for CCDAK: TLS, SASL, ACLs and Client-Side Encryption](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/ccdak-kafka-security-tls-sasl-acls/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 5

*Apache Kafka Fundamentals*

**The topic orders was created with 6 partitions. Consumer throughput is now the bottleneck, and the team wants 12 partitions on the same topic so that more consumers in the group can share the load. Which command makes the change?** Choose one.

- **a.** kafka-topics.sh --bootstrap-server broker:9092 --create --if-not-exists --topic orders --partitions 12
- **b.** kafka-configs.sh --bootstrap-server broker:9092 --entity-type topics --entity-name orders --alter --add-config num.partitions=12
- **c.** kafka-configs.sh --bootstrap-server broker:9092 --entity-type topics --entity-name orders --alter --add-config partitions=12
- **d.** kafka-topics.sh --bootstrap-server broker:9092 --alter --topic orders --partitions 12

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ --if-not-exists makes the create a silent no-op when orders already exists, so the topic keeps 6 partitions.
- **b** ❌ num.partitions is a broker default for new topics created without a partition count, not a topic configuration; it does not change an existing topic.
- **c** ❌ partitions is not a topic configuration, so kafka-configs.sh rejects it. The partition count is changed with kafka-topics.sh --alter.
- **d** ✅ Correct. kafka-topics.sh --alter with --partitions raises the partition count of an existing topic in place.

**The concept.** The partition count of an existing topic is changed with kafka-topics.sh --alter --partitions (or Admin.createPartitions), not with a configuration override.

**Why this is correct.** Partition count is part of the topic's metadata, not one of its configuration overrides. kafka-topics.sh --alter --topic orders --partitions 12 adds six new partitions. kafka-configs.sh only manages configurations such as retention.ms, and neither partitions nor num.partitions is a topic config. A create with --if-not-exists does nothing when the topic exists.

**How to reason it out**

1. Recognise that the topic already exists and only its partition count changes.
2. Separate topic metadata (partitions) from topic configs (retention.ms, cleanup.policy).
3. Pick kafka-topics.sh --alter --partitions with the new total.

> **Exam tip:** More partitions: kafka-topics.sh --alter --partitions N, where N is the new total.

</details>

📖 Learn this topic: [Kafka Topic Configuration, the Admin API and CLI Tools for CCDAK: kafka-topics, kafka-configs and kafka-consumer-groups](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/ccdak-kafka-topic-configuration-admin-api-and-cli/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 6

*Apache Kafka Application Development*

**An order service writes each payment event to Kafka with a `KafkaProducer`. Before it replies to the caller it must know that the broker has acknowledged the record, and it must see any failure as an exception in the same thread. How should it send the record?** Choose one.

- **a.** Call `send(record)` and read the `RecordMetadata` value that it returns
- **b.** Call `send(record).get()` and handle the `ExecutionException` it throws
- **c.** Set `linger.ms=0` so that `send(record)` returns after the acknowledgement
- **d.** Call `send(record, callback)` and reply to the caller on the next line

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ `send()` does not return `RecordMetadata`; it returns a `Future` of it. The metadata is only available once the future completes.
- **b** ✅ Correct. `send()` is asynchronous and returns a `Future<RecordMetadata>`. Calling `get()` blocks until the acknowledgement arrives and rethrows a failure as an `ExecutionException` in the calling thread.
- **c** ❌ `linger.ms` only controls how long a batch waits for more records. Even with 0, `send()` returns as soon as the record is queued, not when the broker acknowledges it.
- **d** ❌ The callback runs later on the producer's network thread. Replying on the next line happens before the acknowledgement, so the service cannot know the outcome yet.

**The concept.** KafkaProducer.send() only queues the record and returns a Future<RecordMetadata>; the result arrives later.

**Why this is correct.** Blocking on the returned future with `get()` turns the asynchronous send into a synchronous one: the thread waits for the broker's response and receives a failure as an `ExecutionException` whose cause is the Kafka error. A callback also reports the result, but on another thread and later, and `linger.ms` has nothing to do with when `send()` returns.

**How to reason it out**

1. Note the requirement: outcome known before replying, failure seen in the same thread.
2. Recall that send() returns a Future and never waits for the broker.
3. Pick the pattern that waits on that Future: get().
4. Reject options that only change batching or report on another thread.

> **Exam tip:** Synchronous send = `producer.send(record).get()`; asynchronous send = a callback.

</details>

📖 Learn this topic: [Kafka Producer for CCDAK: send() and Callbacks, acks, Idempotence, Retries, Batching, Compression and Headers](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-producer-acks-retries-batching-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 7

*Apache Kafka Application Development*

**A producer's callback writes every acknowledged record's offset to an audit database, which takes about 200 ms per call. Since the change, throughput has collapsed and records sent from other application threads through the same producer wait seconds before they leave. What should the developer change?** Choose one.

- **a.** Raise `request.timeout.ms` so that requests stop timing out during the writes
- **b.** Raise `linger.ms` so each callback covers a larger batch
- **c.** Hand the database write from the callback to an executor of its own
- **d.** Raise `max.in.flight.requests.per.connection` to 10 so that more requests overlap

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A longer request timeout hides symptoms but leaves the I/O thread blocked in the callback, so sending stays slow.
- **b** ❌ There is one callback per record, not per batch, so larger batches do not reduce the number of 200 ms calls on the I/O thread.
- **c** ✅ Correct. Callbacks run on the producer's network (I/O) thread. Moving the slow write to the application's own executor lets the callback return and the I/O thread keep sending.
- **d** ❌ The bottleneck is the I/O thread being blocked by the callback, not the number of requests in flight. Values above 5 also make an idempotent producer fail to start.

**The concept.** Producer callbacks execute on the producer's I/O thread, which also sends every batch.

**Why this is correct.** The Kafka documentation warns that callbacks generally execute in the producer's I/O thread and should be fast, or they delay sending for every thread that shares the producer; blocking or expensive work should be handed to your own executor. Tuning in-flight requests, linger or timeouts does not unblock that thread.

**How to reason it out**

1. Identify where the callback runs: the producer's network thread.
2. Connect the 200 ms block to every other send being delayed.
3. Choose the fix that moves the slow work off that thread.
4. Check the tuning options: none of them unblocks the I/O thread.

> **Exam tip:** Keep callbacks fast; push slow or blocking work to your own executor.

</details>

📖 Learn this topic: [Kafka Producer for CCDAK: send() and Callbacks, acks, Idempotence, Retries, Batching, Compression and Headers](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-producer-acks-retries-batching-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 8

*Apache Kafka Application Development*

**A billing service runs three instances. Kafka must share the partitions of the `invoices` topic among the running instances and move a failed instance's partitions to the others automatically. Which setup should each instance use before its poll loop?** Choose one.

- **a.** `group.id=billing` on every instance, then `consumer.subscribe(List.of("invoices"))` followed by `consumer.assign(allInvoicesPartitions)`
- **b.** `group.id=billing` on every instance, then `consumer.subscribe(List.of("invoices"))`
- **c.** `group.id=billing` on every instance, then `consumer.assign(allInvoicesPartitions)`
- **d.** `group.id=billing-<hostname>` on each instance, then `consumer.subscribe(List.of("invoices"))`

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Subscription and manual assignment cannot be combined: the `assign()` call throws `IllegalStateException` ("Subscription to topics, partitions and pattern are mutually exclusive").
- **b** ✅ Correct. With one shared group id, `subscribe()` uses group management: the group coordinator shares the partitions among the members and reassigns them when a member joins, leaves or fails.
- **c** ❌ `assign()` is manual assignment with no group membership: every instance reads every partition itself, so each record is processed three times, and nothing is reassigned when an instance fails.
- **d** ❌ Each instance is the only member of its own group, so each one is assigned every partition and processes every record; there is no sharing between instances.

**The concept.** subscribe() with a shared group.id joins one consumer group and lets Kafka assign partitions; assign() picks partitions by hand with no group membership.

**Why this is correct.** Automatic sharing and failover are what consumer group membership provides. The instances must use the same `group.id` so they are members of one group, and they must call `subscribe()` (to a list of topics or a pattern) so the coordinator assigns and rebalances their partitions. A per-instance group id gives each instance the whole topic, `assign()` fixes the partitions in code with no failover, and mixing `subscribe()` with `assign()` on one consumer is rejected at runtime.

**How to reason it out**

1. Note the two requirements: Kafka shares the partitions, and a failed instance's partitions move automatically.
2. Recall that only group membership gives sharing and rebalancing.
3. Check both parts: one shared group.id and subscribe().
4. Reject per-instance groups, assign(), and mixing subscribe() with assign().

> **Exam tip:** Shared group.id + subscribe() = sharing and failover; assign() = you own the partitions, no failover.

</details>

📖 Learn this topic: [Kafka Consumers for CCDAK: Consumer Groups, Offset Commits, Rebalancing, the KIP-848 Protocol and Static Membership](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-consumer-groups-offsets-rebalancing-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 9

*Apache Kafka Application Development*

**A live dashboard consumer counts page views. After a crash it may lose a few views, but it must never count the same view twice. Automatic commits are disabled. In which order should each polled batch be handled?** Choose one.

- **a.** Process the batch's records, then commit its offsets with commitSync()
- **b.** Set enable.auto.commit=true and process each batch before the next poll()
- **c.** Commit the batch's offsets with commitSync(), then process its records
- **d.** Process each record, then commit that record's offset with commitSync()

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Processing first is at-least-once: a crash after processing but before the commit re-reads the batch and counts those views again.
- **b** ❌ Auto-commit is at-least-once here: the next poll() commits only records already processed, so a crash before it re-reads the batch and counts those views again.
- **c** ✅ Correct. Committing first means a crash during processing restarts after the batch: some views are lost, none is counted twice. That is at-most-once.
- **d** ❌ Committing per record narrows the window but keeps process-then-commit order, so the record in progress at a crash is counted again.

**The concept.** Delivery semantics on the consumer side are decided by the order of processing and committing offsets.

**Why this is correct.** At-most-once means committing the position before the work: if the consumer dies mid-batch, the group resumes after the committed offsets and the unprocessed records are never seen again, but nothing is processed twice. Process-then-commit, per-record commits and auto-commit with processing before the next poll() are all at-least-once and can repeat work after a crash.

**How to reason it out**

1. Read the tolerance: loss is acceptable, duplicates are not.
2. Recall that a crash replays everything after the last committed offset.
3. Commit before processing so nothing can be replayed.
4. Reject the options that commit only after processing; they replay on a crash.

> **Exam tip:** Commit then process = at most once; process then commit = at least once.

</details>

📖 Learn this topic: [Kafka Delivery Semantics for CCDAK: At-Most-Once, At-Least-Once, Exactly-Once and Transactions](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-exactly-once-transactions-delivery-semantics-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 10

*Apache Kafka Application Development*

**A producer writes order totals with `value.serializer=org.apache.kafka.common.serialization.DoubleSerializer`. A new consumer team asks what they must configure so that their Java consumer reads the values correctly. What should they be told?** Choose one.

- **a.** Use the value deserializer of their choice, because the broker converts each value to the format that the consumer group requests
- **b.** Set `value.deserializer` to `DoubleDeserializer`, because the broker stores the bytes exactly as the producer wrote them
- **c.** Set the topic's `message.format` to `double`, because the broker then validates and converts the value bytes
- **d.** Set `value.deserializer` to `StringDeserializer`, because the broker sends values to consumers as UTF-8 text

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Brokers do not know or convert data formats. A fetch returns the same bytes that the producer sent.
- **b** ✅ Correct. Kafka stores keys and values as byte arrays and never converts them. The consumer must apply the deserializer that reverses the producer's serializer.
- **c** ❌ There is no topic configuration that declares a value type. Topic configs cover retention, compaction, compression and similar settings, not data formats.
- **d** ❌ Values are not sent as text. A `StringDeserializer` would turn the eight bytes of a double into unreadable characters.

**The concept.** Kafka records are opaque byte arrays to the broker; serialization is a contract between producer and consumer.

**Why this is correct.** The producer's serializer turns the Java object into bytes, the broker appends those bytes to the log unchanged, and the consumer's deserializer must turn them back. Nothing on the broker declares or checks the value type, so the two applications have to agree. A schema registry can make that agreement explicit, but the broker itself still only sees bytes.

**How to reason it out**

1. Note that the producer uses DoubleSerializer.
2. Recall that the broker stores and returns bytes unchanged.
3. Choose the deserializer that reverses the producer's serializer: DoubleDeserializer.

> **Exam tip:** The broker stores bytes; the consumer's deserializer must mirror the producer's serializer.

</details>

📖 Learn this topic: [Kafka Serialization for CCDAK: Serializers, Serdes, Avro, Protobuf, Schema Registry, Schema Evolution and Event Modelling](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-serialization-schema-registry-evolution-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 11

*Apache Kafka Streams*

**A Kafka Streams application enriches shipments with each customer's current delivery address. Addresses arrive on a topic keyed by customer ID, and a customer can change address many times. Each application instance should keep only the address data for the partitions it is assigned. How should the application read the address topic?** Choose one.

- **a.** As a KStream with a tumbling window, so old addresses age out of the store
- **b.** As a GlobalKTable, so each new record for a key replaces the previous one
- **c.** As a KStream, so each address record is processed as a separate event
- **d.** As a KTable, so each new record for a key replaces the previous one

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Windowing groups events by time for aggregations; it does not model one current address per customer.
- **b** ❌ A GlobalKTable also keeps the latest value per key, but every instance reads and stores every partition, which breaks the stated requirement.
- **c** ❌ A KStream treats every record as an independent event. It holds no current value per customer to look up.
- **d** ✅ Correct. A KTable treats the topic as a changelog: the latest value per key is the current state, and each instance holds only the partitions of its tasks.

**The concept.** KStream = record stream (every record is an event); KTable = changelog stream (latest value per key, partitioned); GlobalKTable = full copy on every instance.

**Why this is correct.** An address topic is naturally a changelog: only the newest record per customer matters. builder.table() reads it as a KTable, which upserts each key, and a KTable is partitioned like its topic, so an instance keeps only its assigned partitions. A GlobalKTable would also give the latest address but replicates the whole topic to every instance. A KStream keeps no per-key state at all.

**How to reason it out**

1. Spot the data shape: many updates per key, only the latest matters.
2. That is changelog (table) semantics, not event (stream) semantics.
3. Choose between KTable and GlobalKTable with the partition constraint.
4. Partitioned state per instance means KTable.

> **Exam tip:** Latest value per key and partitioned state: KTable. Full copy on every instance: GlobalKTable.

</details>

📖 Learn this topic: [Kafka Streams DSL for CCDAK: KStream, KTable, GlobalKTable, Aggregations, Joins, Windowing and Serdes](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-streams-dsl-joins-windowing-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 12

*Apache Kafka Streams*

**An application reads the topic customer-addresses with builder.table() and materializes it in a store. The records below arrive in order for the same key. A developer then queries the store for c1.
```
key=c1  value="Paris"
key=c1  value=null
```
What does the lookup return?** Choose one.

- **a.** null, because the null-value record deletes c1 from the table
- **b.** "Paris", because a key is removed when log compaction runs
- **c.** "Paris", because KTables ignore records whose value is null
- **d.** An error, because builder.table() rejects records with a null value

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. In a KTable a record with a null value is a tombstone: it removes the key from the table and its store.
- **b** ❌ Topic compaction affects the log on the broker, not the Streams table. The store deletes the key as soon as the tombstone is processed.
- **c** ❌ Null values are not ignored by a KTable. They are delete markers, so the earlier "Paris" is removed.
- **d** ❌ Null values are valid input for a table and are processed as deletes; they raise no error.

**The concept.** A null value in a KTable's input is a tombstone: it deletes the key.

**Why this is correct.** KTables apply upsert semantics: a non-null value inserts or replaces the row for its key, and a null value deletes it. The table also forwards the delete downstream (toStream() shows c1 -> null). This is independent of broker log compaction, which later removes old records from the topic itself. Tested on Kafka Streams 4.1.1: after the two records the store returned null for c1.

**How to reason it out**

1. Recall that a KTable treats records as upserts by key.
2. Recall the special meaning of a null value: delete.
3. Apply it: the second record removes c1.
4. Separate this from broker-side compaction, which is not involved.

> **Exam tip:** KTable input with value null = delete that key.

</details>

📖 Learn this topic: [Kafka Streams DSL for CCDAK: KStream, KTable, GlobalKTable, Aggregations, Joins, Windowing and Serdes](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-streams-dsl-joins-windowing-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 13

*Apache Kafka Streams*

**A Kafka Streams application counts page views per user with `groupByKey().count()` and passes no store supplier or `Materialized` settings. Where is the count state kept on each instance?** Choose one.

- **a.** In a RocksDB store on local disk under `state.dir`, with no changelog topic behind it
- **b.** In a RocksDB store on local disk under `state.dir`, backed by a changelog topic
- **c.** In a hash map on the JVM heap, with no changelog topic behind it
- **d.** In a hash map on the JVM heap, backed by a changelog topic in the Kafka cluster

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ The store is RocksDB, but change logging is on by default. Only `withLoggingDisabled()` removes the changelog.
- **b** ✅ Correct. The DSL's default key-value store is persistent RocksDB in the state directory, and logging is enabled by default, so a changelog topic backs it.
- **c** ❌ Neither half is the default. The DSL's default store is persistent RocksDB, and change logging is on unless you call `withLoggingDisabled()`.
- **d** ❌ That describes an in-memory store, which you must ask for explicitly (for example with `Stores.inMemoryKeyValueStore`). It is not the default.

**The concept.** Kafka Streams keeps state in local state stores. The default for the DSL is a persistent RocksDB store in `state.dir`; every store is backed by a changelog topic unless logging is disabled.

**Why this is correct.** Stateful DSL operations such as `count()` materialize a key-value store. Without a store supplier, Kafka Streams uses a persistent RocksDB store in the instance's state directory (default `/tmp/kafka-streams`) and writes each update to a compacted changelog topic so the state can be rebuilt elsewhere. An in-memory store is an explicit choice, and a changelog is removed only on request.

**How to reason it out**

1. Note that no store supplier is given, so the default applies.
2. The default key-value store type is persistent (RocksDB) on local disk.
3. Change logging is on unless it is disabled.
4. So: local RocksDB plus a changelog topic.

> **Exam tip:** Default DSL store: local RocksDB in state.dir, plus a changelog topic for recovery.

</details>

📖 Learn this topic: [Kafka Streams State, Fault Tolerance and Scaling for CCDAK: State Stores, Changelogs, Tasks, Standbys and Exactly-Once](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-streams-state-fault-tolerance-scaling-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 14

*Kafka Connect*

**A team keeps order events in a Kafka topic. The support portal searches a separate search index, and the team wants the events copied into that index with Kafka Connect rather than a consumer application they write themselves. Which kind of connector does the job?** Choose one.

- **a.** A source connector that consumes the topic and writes to the index
- **b.** A source connector that polls the index and writes to the topic
- **c.** A sink connector that polls the index and writes to the topic
- **d.** A sink connector that consumes the topic and writes to the index

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Source connectors import data into Kafka from an external system; they do not consume topics.
- **b** ❌ This is a real source pattern, but it moves data in the wrong direction, from the index into Kafka.
- **c** ❌ A sink connector reads from Kafka; polling an external system and writing to Kafka is a source connector's job.
- **d** ✅ Correct. A sink connector exports data: its tasks consume Kafka topics and write the records to the external system.

**The concept.** Direction names the connector: a source connector imports data from an external system into Kafka; a sink connector exports data from Kafka topics to an external system.

**Why this is correct.** The data starts in a Kafka topic and ends in the search index, so it is exported from Kafka. Exporting is what sink connectors do: the framework runs sink tasks as Kafka consumers and hands them batches of records to write. A source connector does the opposite and produces into Kafka.

**How to reason it out**

1. Find where the data starts: a Kafka topic.
2. Find where it must end: the external search index.
3. Out of Kafka means a sink; into Kafka means a source.
4. Choose the sink connector that consumes the topic.

> **Exam tip:** Source = into Kafka. Sink = out of Kafka.

</details>

📖 Learn this topic: [Kafka Connect Concepts for CCDAK: Source and Sink Connectors, CDC, Workers, Tasks, Converters and SMTs](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-connect-source-sink-converters-smt-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 15

*Kafka Connect*

**A retailer wants each click event enriched with the customer's current loyalty tier and written to a new topic. Click events and loyalty tiers are already in Kafka, on two topics keyed by customer ID; tiers change a few times a year. Which approach meets the requirement?** Choose one.

- **a.** A source connector that reads both Kafka topics and writes the joined events
- **b.** A sink connector with a transform that looks up each click's loyalty tier
- **c.** A Kafka Streams application that joins the clicks with a table of the tiers
- **d.** A Connect worker that merges the click and tier topics with chained transforms

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Source connectors read from external systems, not from Kafka topics, and Connect has no join operation.
- **b** ❌ A single message transform sees one record at a time and has no access to another topic's data, so it cannot look up the tier.
- **c** ✅ Correct. Combining two topics by key is a stateful join, which is what Kafka Streams provides; the tier topic is read as a table of the latest value per customer.
- **d** ❌ A chain of transforms still works on one record at a time; chaining them does not give access to a second topic.

**The concept.** Kafka Connect moves data between Kafka and external systems; processing data that is already in Kafka, such as joins and aggregations, is a stream-processing job for Kafka Streams.

**Why this is correct.** Both inputs are Kafka topics and the output is a Kafka topic, so nothing has to be imported or exported. The work is a join between a stream (clicks) and a table (latest tier per customer), which needs state across records. Connect's transforms are single-message: they can change, route or drop one record but cannot combine it with records from another topic.

**How to reason it out**

1. Note that the data is already in Kafka and stays there.
2. Recognise the job as a key-based join across two topics.
3. Remember that Connect transforms handle one record at a time.
4. Choose Kafka Streams for stateful processing inside Kafka.

> **Exam tip:** Connect moves data in and out of Kafka; Kafka Streams processes it inside Kafka.

</details>

📖 Learn this topic: [Kafka Connect Concepts for CCDAK: Source and Sink Connectors, CDC, Workers, Tasks, Converters and SMTs](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-connect-source-sink-converters-smt-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 16

*Kafka Connect*

**A team runs one sink connector on a single Connect worker. They now need the connector to keep running if that machine fails, with its tasks moving to another machine automatically. Connector settings should be managed centrally rather than in files on each host. How should the team run Kafka Connect?** Choose one.

- **a.** Run several workers in distributed mode with the same group.id
- **b.** Run one worker in standalone mode with a larger tasks.max value
- **c.** Run one worker in distributed mode with a larger tasks.max value
- **d.** Run several workers in standalone mode with the same group.id

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. Distributed workers that share a group.id form one Connect cluster, store configs in Kafka and reassign tasks when a worker fails.
- **b** ❌ More tasks add parallelism inside one process. They do nothing for the loss of that single machine.
- **c** ❌ A single distributed worker still has nowhere to move tasks when its host fails; fault tolerance needs more than one worker.
- **d** ❌ Standalone workers do not form a cluster. Each is an independent process, so a failed host's connectors do not move anywhere.

**The concept.** Standalone mode is one process with local state; distributed mode is a group of workers that share state in Kafka topics and rebalance work.

**Why this is correct.** Distributed workers join a group named by group.id, keep connector configs, offsets and status in Kafka topics, and are managed through the REST API. When one worker leaves the group, its connectors and tasks are reassigned to the others. Standalone mode runs everything in one process and keeps source offsets in a local file, so it has no failover. Raising tasks.max adds parallelism but no fault tolerance.

**How to reason it out**

1. Note the two needs: automatic failover and central configuration.
2. Failover requires several workers that coordinate.
3. Only distributed mode forms a worker group with shared state in Kafka.
4. Choose several distributed workers sharing one group.id.

> **Exam tip:** Need failover or scaling across machines: distributed mode, several workers, one group.id.

</details>

📖 Learn this topic: [Configuring and Deploying Kafka Connect Connectors for CCDAK: Modes, REST API, Scaling, Errors and DLQs](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-connect-rest-api-error-handling-dlq-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 17

*Application Testing*

**An OrderService publishes one record, keyed by order ID, to the orders topic each time placeOrder() runs. A unit test must check the topic, key and value of what the service sent, run in milliseconds and need no broker. What should the test inject into the service?** Choose one.

- **a.** A MockProducer created with autoComplete true, then assert on its history() list
- **b.** A TopologyTestDriver built around the service, then read orders with a TestOutputTopic
- **c.** A MockConsumer assigned to the orders topic, then assert on the records poll() returns
- **d.** A KafkaProducer pointed at localhost:9092, then assert on the RecordMetadata from send()

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. MockProducer implements Producer, completes each send at once when autoComplete is true, and history() returns every ProducerRecord the code sent, with topic, key and value.
- **b** ❌ TopologyTestDriver runs a Kafka Streams Topology. A plain producer-based service has no topology to give it.
- **c** ❌ MockConsumer stands in for a consumer. Records sent by the service never reach it, because nothing connects a mock consumer to a producer.
- **d** ❌ A real KafkaProducer needs a running broker, which breaks the stated constraint, and RecordMetadata does not carry the key or value.

**The concept.** MockProducer (kafka-clients) implements the Producer interface in memory, so producer code can be unit tested without a broker.

**Why this is correct.** Code that depends on the Producer interface can receive a MockProducer in a test. With autoComplete true every send() completes successfully at once, and history() returns the ProducerRecords in send order, so the test can assert on topic, key and value. A real KafkaProducer needs a broker; MockConsumer and TopologyTestDriver test other kinds of code.

**How to reason it out**

1. Identify what is under test: code that calls a producer.
2. The constraint rules out anything needing a broker.
3. Pick the in-memory double that implements Producer.
4. Assert on the records it captured with history().

> **Exam tip:** Unit-test producer code with MockProducer and assert on history().

</details>

📖 Learn this topic: [Testing Kafka Applications for CCDAK: MockProducer, MockConsumer, TopologyTestDriver and Integration Tests](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-testing-mockproducer-topologytestdriver-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 18

*Application Testing*

**A service sends each payment event with a callback that increments a failedSends metric when the callback receives an exception. A unit test must prove the metric goes up when a send times out, exercising the callback path exactly as a real broker timeout would. Which test setup does that?** Choose one.

- **a.** Create MockProducer with autoComplete false, send, then call errorNext() with a TimeoutException
- **b.** Create MockProducer with autoComplete true, send, then call errorNext() with a TimeoutException
- **c.** Create MockProducer with autoComplete true and set its sendException field to a TimeoutException
- **d.** Create MockProducer with autoComplete false, send, then call completeNext() on the pending send

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Correct. The send stays pending; errorNext() completes the oldest pending send with the exception, so the callback receives it and the future fails with it.
- **b** ❌ With autoComplete true the send already completed successfully, so the callback ran without an error. errorNext() then finds nothing pending and returns false.
- **c** ❌ sendException makes send() itself throw. The callback is never invoked, so this tests a different path from a broker timeout.
- **d** ❌ completeNext() completes the pending send successfully, so the callback receives no exception and the metric stays unchanged.

**The concept.** MockProducer(autoComplete false) keeps sends pending so a test decides how each one ends: completeNext() for success, errorNext(e) for failure.

**Why this is correct.** A real broker timeout reaches the application asynchronously, through the callback and the future. To reproduce that, the send must still be pending when the test injects the error, which needs autoComplete false; errorNext(new TimeoutException(...)) then completes it exceptionally and runs the callback with the exception (run on Kafka 4.1.1). With autoComplete true there is nothing left to fail: errorNext() returns false. The sendException field throws from send() and never calls the callback.

**How to reason it out**

1. Ask how a real timeout reaches the code: via the callback.
2. The send must still be pending when the error is injected.
3. That needs autoComplete false.
4. errorNext() fails the pending send; completeNext() would succeed it.
5. sendException throws synchronously instead, skipping the callback.

> **Exam tip:** Callback error paths: autoComplete false plus errorNext(); sendException tests a send() that throws.

</details>

📖 Learn this topic: [Testing Kafka Applications for CCDAK: MockProducer, MockConsumer, TopologyTestDriver and Integration Tests](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-testing-mockproducer-topologytestdriver-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 19

*Application Observability*

**An operator attaches a JMX console to the JVM of an invoicing service whose `KafkaConsumer` sets `client.id=invoice-reader`. The operator wants the consumer-wide `records-lag-max` and `records-consumed-rate` values. Which MBean holds them?** Choose one.

- **a.** `kafka.consumer:type=consumer-metrics,client-id=invoice-reader`
- **b.** `kafka.server:type=FetcherLagMetrics,client-id=invoice-reader`
- **c.** `kafka.consumer:type=consumer-fetch-manager-metrics,client-id=invoice-reader`
- **d.** `kafka.consumer:type=consumer-coordinator-metrics,client-id=invoice-reader`

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ `consumer-metrics` holds connection and poll-loop metrics such as `connection-count`, `time-between-poll-max` and `last-poll-seconds-ago`.
- **b** ❌ `kafka.server` MBeans are registered by brokers, not by a client JVM; broker fetcher lag describes follower replicas copying from leaders.
- **c** ✅ Correct. Fetch-related consumer metrics, including the consumer-wide `records-lag-max` and `records-consumed-rate`, live in the `consumer-fetch-manager-metrics` group, tagged by `client-id`.
- **d** ❌ The coordinator group holds group-membership metrics such as `commit-rate`, `rebalance-rate-per-hour` and `heartbeat-rate`, not fetch lag or consumption rate.

**The concept.** Java clients register their metrics as JMX MBeans named `kafka.<client type>:type=<metric group>,client-id=<client.id>` (plus `topic`/`partition` tags for per-partition metrics).

**Why this is correct.** The consumer groups its metrics by job: `consumer-fetch-manager-metrics` for fetching (bytes and records consumed, fetch latency, `records-lag`/`records-lead`), `consumer-coordinator-metrics` for group membership and commits, and `consumer-metrics` for connections and the poll loop. Lag and consumption rate are fetch metrics. Broker MBeans under `kafka.server` never appear in a client's JVM.

**How to reason it out**

1. Identify the two metrics wanted: lag and consumption rate.
2. Recall that both come from the fetcher, which tracks positions and log end offsets.
3. Match the fetcher to the `consumer-fetch-manager-metrics` group with the client's `client-id` tag.

> **Exam tip:** Consumer lag and consumption rates are in `consumer-fetch-manager-metrics`; commits and rebalances are in `consumer-coordinator-metrics`.

</details>

📖 Learn this topic: [Monitoring Kafka Applications for CCDAK: Client Metrics, JMX, Consumer Lag, the Group Tool, Admin API Lag Checks and Kafka Streams Metrics](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-metrics-consumer-lag-monitoring-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

## Question 20

*Application Observability*

**A consumer in a classic-protocol group logs "consumer poll timeout has expired" and then rejoins the group, again and again. Each `poll()` returns up to 500 records, and each record takes about a second to write to a slow database. Which change removes the cause without touching the processing code?** Choose one.

- **a.** Lower `heartbeat.interval.ms` so heartbeats reach the coordinator more often between each poll
- **b.** Lower `max.poll.records` so each poll's batch is processed inside `max.poll.interval.ms`
- **c.** Raise `fetch.max.wait.ms` so each poll waits on the broker for more records to process
- **d.** Raise `session.timeout.ms` so the coordinator waits longer for heartbeats while records are processed

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ More frequent heartbeats do not help: the heartbeat thread is healthy. The poll loop is what overruns its limit.
- **b** ✅ Correct. The limit is on the time between `poll()` calls. Fewer records per poll means each batch finishes in time, so the consumer stays in the group.
- **c** ❌ This changes how long the broker holds a fetch for more data. It does nothing about the time spent processing a batch between polls.
- **d** ❌ Heartbeats come from a background thread and are still being sent. The member leaves because `poll()` is late, which `session.timeout.ms` does not govern.

**The concept.** `max.poll.interval.ms` (default 5 minutes) is the longest a consumer may go between `poll()` calls before it is treated as failed and leaves the group.

**Why this is correct.** 500 records at about a second each is over 8 minutes per batch, past the default 5-minute `max.poll.interval.ms`. The client's own log message names the two fixes: raise `max.poll.interval.ms` or lower `max.poll.records`. Session and heartbeat settings govern the separate liveness check made by the heartbeat thread, which is working.

**How to reason it out**

1. Read the log: the poll timeout, not the session timeout, expired.
2. Estimate time per batch: records per poll × time per record.
3. Shrink the batch (or raise the interval) so a batch fits inside `max.poll.interval.ms`.

> **Exam tip:** "Poll timeout has expired" means processing between polls is too slow: lower `max.poll.records` or raise `max.poll.interval.ms`.

</details>

📖 Learn this topic: [Troubleshooting Kafka Applications for CCDAK: Producer Errors and Timeouts, Rebalance Loops, Duplicates, Ordering, Poison Pills, Connect and Streams Failures](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-troubleshooting-errors-rebalances-lag-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)

---

[← Back to the CCDAK study guide](README.md)
