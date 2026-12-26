# CCDAK Study Guide: Confluent Certified Developer for Apache Kafka

A free, open study guide for the **Confluent Certified Developer for Apache Kafka (CCDAK)** exam. It covers every domain and topic in the official exam guide as a checklist, lists the facts worth memorizing, and links each topic to a full lesson.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/confluent-certified-developer-for-apache-kafka/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/confluent-certified-developer-for-apache-kafka/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Apache Kafka Fundamentals](#domain-1-apache-kafka-fundamentals)
  - [Domain 2: Apache Kafka Application Development](#domain-2-apache-kafka-application-development)
  - [Domain 3: Apache Kafka Streams](#domain-3-apache-kafka-streams)
  - [Domain 4: Kafka Connect](#domain-4-kafka-connect)
  - [Domain 5: Application Testing](#domain-5-application-testing)
  - [Domain 6: Application Observability](#domain-6-application-observability)
- [How to study for CCDAK](#how-to-study-for-ccdak)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | CCDAK |
| Level | Associate |
| Questions | Not published |
| Time limit | 90 min |
| Passing score | Pass / fail |
| Format | Multiple choice, multiple response, matching & build list |
| Exam fee | $150 |
| Valid for | 2 years |

Exam details change. Always confirm them in the official [Confluent Certification for Apache Kafka (CCDAK exam guide and FAQ)](https://www.confluent.io/certification/) from Confluent.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Apache Kafka Fundamentals](#domain-1-apache-kafka-fundamentals) | 23% | 4 |
| 2 | [Apache Kafka Application Development](#domain-2-apache-kafka-application-development) | 29% | 5 |
| 3 | [Apache Kafka Streams](#domain-3-apache-kafka-streams) | 12% | 2 |
| 4 | [Kafka Connect](#domain-4-kafka-connect) | 15% | 2 |
| 5 | [Application Testing](#domain-5-application-testing) | 8% | 1 |
| 6 | [Application Observability](#domain-6-application-observability) | 13% | 2 |

That is 6 domains and 16 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

Confluent's published weights add up to 99%. The largest domain is shown one point higher here (29% instead of 28%) so the total is 100%.

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Apache Kafka Fundamentals

**Weight: 23%.** Kafka’s data model and architecture as a developer meets it: topics, partitions, offsets and ordering, replication and retention, connecting securely, and working with topics through the Admin API and the command line.

- [ ] **Topics, partitions, offsets and ordering**
  <br>Understand Kafka core concepts including partitions, topics and ordering; topics, partitions and offsets (data model); message keying and key hashing; how the partitioner places records and what ordering Kafka guarantees.
  - 📖 Lesson: [Kafka Topics, Partitions, Offsets and Ordering for CCDAK: Keys, Partitioners and Ordering Guarantees](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-topics-partitions-offsets-ordering/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: A topic is a set of partitions; each partition is an append-only log of immutable records. To change data, append a new event with the same key.
  - Must know: A record's address is topic + partition + offset. Offsets of committed records never reset or get reused; transaction markers and compaction leave gaps.
- [ ] **Replication, retention and how a cluster behaves**
  <br>Data replication (leaders, followers, in-sync replicas, min.insync.replicas), data retention (time, size, log compaction), Kafka basic principles and distributed-systems behaviour as clients see it (brokers, controllers, KRaft).
  - 📖 Lesson: [Kafka Replication, Retention and Log Compaction for CCDAK: ISR, acks, Leaders and Cleanup Policies](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-replication-retention-log-compaction/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: Each partition has one leader that takes all writes and followers that fetch from it. The replication factor counts the leader and can be at most the number of brokers; asking for more fails with InvalidReplicationFactorException.
  - Must know: A follower leaves the ISR when it has not caught up to the leader's log end offset within replica.lag.time.max.ms (30 s by default), and rejoins once it catches up; it stays a replica throughout.
- [ ] **Connecting to a secured Kafka cluster**
  <br>Connect to a secured Apache Kafka cluster; Kafka security (TLS encryption, SASL authentication mechanisms, ACL authorisation as a client experiences it); data security (encryption) — client-side configuration only, not cluster administration.
  - 📖 Lesson: [Connecting to a Secured Kafka Cluster for CCDAK: TLS, SASL, ACLs and Client-Side Encryption](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/ccdak-kafka-security-tls-sasl-acls/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: security.protocol combines two choices: SSL means TLS encryption and SASL means a credential login. Only SSL and SASL_SSL encrypt traffic; the default is PLAINTEXT, and ssl.* settings do nothing without the right protocol.
  - Must know: A protocol mismatch gives no security error: the client never gets metadata, so send() fails with TimeoutException after max.block.ms.
- [ ] **Topic configuration, the Admin API and command-line tools**
  <br>Define topic configurations like partitions (partition count, replication factor, cleanup policy, retention overrides); understand the Kafka Admin API; work with Kafka from the command line (kafka-topics, console producer and consumer, kafka-consumer-groups); Kafka tools and APIs.
  - 📖 Lesson: [Kafka Topic Configuration, the Admin API and CLI Tools for CCDAK: kafka-topics, kafka-configs and kafka-consumer-groups](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/ccdak-kafka-topic-configuration-admin-api-and-cli/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: Partitions can only be added (kafka-topics.sh --alter --partitions or Admin.createPartitions); a decrease fails with InvalidPartitionsException. Adding partitions leaves old records in place but remaps many keys to new partitions.
  - Must know: Replication factor is at most the number of brokers and is changed after creation only by partition reassignment, never by kafka-topics.sh --alter or kafka-configs.sh.

### Domain 2: Apache Kafka Application Development

**Weight: 29%.** Writing producers and consumers that behave correctly: batching, compression, acknowledgements and retries, consumer groups and offsets, delivery semantics, serialization and schemas, and tuning and deploying clients.

- [ ] **Producing records**
  <br>Produce to topics with the producer API; acks, idempotence, retries and delivery timeouts; batching (batch.size, linger.ms) and compression; error handling (retryable v. non-retryable errors, callbacks); message headers.
  - 📖 Lesson: [Kafka Producer for CCDAK: send() and Callbacks, acks, Idempotence, Retries, Batching, Compression and Headers](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-producer-acks-retries-batching-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: send() returns a Future at once; get() makes it synchronous, a Callback keeps it asynchronous. send().get() in a loop kills batching and throughput.
  - Must know: On failure a callback receives non-null metadata (offset -1) with the exception: test exception != null. Callbacks run on the producer's I/O thread, so keep them fast; same-partition callbacks run in send order.
- [ ] **Consuming records and consumer groups**
  <br>Consume from topics with the consumer API; consumer groups, partition assignment and rebalancing (including the KIP-848 consumer protocol); offset commits (automatic, synchronous, asynchronous) and auto.offset.reset; parallelism through partitions; poll loop behaviour.
  - 📖 Lesson: [Kafka Consumers for CCDAK: Consumer Groups, Offset Commits, Rebalancing, the KIP-848 Protocol and Static Membership](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-consumer-groups-offsets-rebalancing-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: Instances that share a topic use the same group.id and subscribe(); assign() fixes partitions with no membership or failover, still needs a group.id to commit, shows an Empty group with no members, and mixing it with subscribe() throws IllegalStateException.
  - Must know: subscribe(Pattern) takes a Java regex (logs\..* matches logs.web; * repeats the previous character, it is not a glob) and picks up new matching topics on the next metadata refresh; the Collection form takes literal topic names only.
- [ ] **Delivery and processing semantics**
  <br>Implement processing semantics such as exactly once / at least once (and at most once); idempotent producers, transactions and read_committed consumers; where duplicates and losses come from and how commit order controls them.
  - 📖 Lesson: [Kafka Delivery Semantics for CCDAK: At-Most-Once, At-Least-Once, Exactly-Once and Transactions](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-exactly-once-transactions-delivery-semantics-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: At-most-once: commit offsets, then process (a crash loses the rest of the batch). At-least-once: process, then commit (a crash or a rebalance before the commit repeats records).
  - Must know: enable.auto.commit commits offsets of records poll() has already returned: at-least-once when every record is processed before the next poll, loss possible when records are handed to other threads.
- [ ] **Serialization, schemas and data modelling**
  <br>Understand serialization and deserialization (SerDe); serialization formats (Avro, JSON, Protobuf); Schema Registry, subjects and compatibility modes; schema evolution; model Kafka datasets (event design, keys, topic-per-event-type choices, data modelling).
  - 📖 Lesson: [Kafka Serialization for CCDAK: Serializers, Serdes, Avro, Protobuf, Schema Registry, Schema Evolution and Event Modelling](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-serialization-schema-registry-evolution-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: An Apache Kafka broker stores opaque bytes and checks nothing: the consumer's deserializer must match the producer's serializer, and a mismatch of the right length decodes silently into nonsense.
  - Must know: A serializer named by class needs a public no-argument constructor and gets its settings through configure(); otherwise pass instances to the KafkaProducer or KafkaConsumer constructor, or pair them with Serdes.serdeFrom(serializer, deserializer) for Kafka Streams.
- [ ] **Tuning and deploying Kafka clients**
  <br>Tune Kafka applications (client configuration and tuning for batching and parallelism, throughput versus latency, performance tuning and scaling); deploy Kafka clients and applications, for example with Docker or Kubernetes.
  - 📖 Lesson: [Tuning and Deploying Kafka Clients for CCDAK: Latency, Fetch and Poll Settings, Partitions, Threads, Shutdown, Static Membership and Kafka Streams on Kubernetes](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-client-tuning-scaling-deployment-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: A producer batch waits for batch.size or linger.ms and a fetch waits for fetch.min.bytes or fetch.max.wait.ms; at low volume the timers decide, so lowering linger.ms and fetch.min.bytes is what cuts end-to-end latency.
  - Must know: For throughput, raise linger.ms and fetch.min.bytes so both sides send fewer, larger requests; the low-latency settings cost more requests, worse compression and more broker CPU per record at high volume.

### Domain 3: Apache Kafka Streams

**Weight: 12%.** Writing Kafka Streams applications: the DSL’s streams and tables, stateless and stateful operations, joins and windows, and how state, fault tolerance and scaling work.

- [ ] **The Kafka Streams DSL**
  <br>Write Kafka Streams applications: KStream, KTable and GlobalKTable; stateless operations (filter, map, branch); stateful operations (grouping, aggregation, counting); joins and co-partitioning; windowing (tumbling, hopping, sliding, session) and grace periods; SerDes in Streams.
  - 📖 Lesson: [Kafka Streams DSL for CCDAK: KStream, KTable, GlobalKTable, Aggregations, Joins, Windowing and Serdes](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-streams-dsl-joins-windowing-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: An application builds its DSL with StreamsBuilder, calls build() for a Topology, then runs new KafkaStreams(topology, props).start(); application.id and bootstrap.servers are required.
  - Must know: KStream = events; KTable = latest value per key, where a null value deletes the key; GlobalKTable = the whole table on every instance, bootstrapped before processing starts.
- [ ] **State, fault tolerance and scaling in Kafka Streams**
  <br>State stores and changelog topics, repartition topics, tasks and threads, standby replicas, scaling a Streams application by instances, processing guarantees (exactly_once_v2) and deploying Streams applications (Docker/Kubernetes).
  - 📖 Lesson: [Kafka Streams State, Fault Tolerance and Scaling for CCDAK: State Stores, Changelogs, Tasks, Standbys and Exactly-Once](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-streams-state-fault-tolerance-scaling-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: Stateful operations use a persistent RocksDB store under state.dir by default; in-memory stores are an explicit choice and replay their whole changelog on every restart.
  - Must know: Every store is backed by a compacted --changelog topic with one partition per task, unless withLoggingDisabled() removes it, in which case moved tasks start empty.

### Domain 4: Kafka Connect

**Weight: 15%.** Moving data in and out of Kafka without custom code: source, sink and CDC connectors, workers, tasks, converters and transforms, and configuring and running connectors reliably.

- [ ] **Kafka Connect concepts**
  <br>Understand Kafka Connect core concepts including sink, source and CDC; workers, connectors and tasks; converters and their link to serialization; single message transforms (SMTs); offsets and internal topics.
  - 📖 Lesson: [Kafka Connect Concepts for CCDAK: Source and Sink Connectors, CDC, Workers, Tasks, Converters and SMTs](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-connect-source-sink-converters-smt-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: Source connectors import into Kafka and sink connectors export from it; every pipeline between two external systems passes through a topic.
  - Must know: Connect copies data; Kafka Streams computes it. SMTs are single-record and stateless, so joins, aggregations, windows and de-duplication belong in Streams, often chained with a sink connector.
- [ ] **Configuring and deploying connectors**
  <br>Configure and deploy connectors: standalone versus distributed mode, the Connect REST API, scaling with tasks.max, error tolerance, dead letter queues and restarts. System-specific connectors and plugin development are out of scope.
  - 📖 Lesson: [Configuring and Deploying Kafka Connect Connectors for CCDAK: Modes, REST API, Scaling, Errors and DLQs](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-connect-rest-api-error-handling-dlq-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: Standalone is one process with configs from files and offsets in a local file; distributed workers share a group.id, keep configs, offsets and status in compacted Kafka topics and fail over.
  - Must know: Two Connect clusters on one Kafka cluster must differ in group.id and all three internal topic names; the config topic has exactly one partition.

### Domain 5: Application Testing

**Weight: 8%.** Testing Kafka applications at the right level: unit tests with mock clients and the Streams test driver, and integration tests against a real broker.

- [ ] **Testing Kafka client and Streams applications**
  <br>Test Kafka client applications: MockProducer and MockConsumer, TopologyTestDriver for Kafka Streams, testing serializers and schemas, and integration tests against a real broker (for example with Testcontainers); what each level can and cannot catch.
  - 📖 Lesson: [Testing Kafka Applications for CCDAK: MockProducer, MockConsumer, TopologyTestDriver and Integration Tests](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-testing-mockproducer-topologytestdriver-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: MockProducer and MockConsumer live in kafka-clients; TopologyTestDriver, TestInputTopic, TestOutputTopic and MockProcessorContext live in kafka-streams-test-utils. None needs a broker.
  - Must know: MockProducer with autoComplete true completes every send at once; with autoComplete false sends stay pending until completeNext() or errorNext(e), one at a time, oldest first, and flush() completes them all successfully.

### Domain 6: Application Observability

**Weight: 13%.** Seeing what a Kafka application is doing and fixing it: client metrics, consumer lag and monitoring, and troubleshooting common producer, consumer, Streams and Connect problems.

- [ ] **Metrics and monitoring Kafka applications**
  <br>Monitor applications; application metrics (producer, consumer and Streams client metrics exposed over JMX); consumer lag and how to read it; what to alert on.
  - 📖 Lesson: [Monitoring Kafka Applications for CCDAK: Client Metrics, JMX, Consumer Lag, the Group Tool, Admin API Lag Checks and Kafka Streams Metrics](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-metrics-consumer-lag-monitoring-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: Client metrics live in the client's JVM as MBeans named :type=,client-id=…; consumer lag is in consumer-fetch-manager-metrics, and per-partition records-lag needs the MBean with both topic and partition tags.
  - Must know: Give every client a unique, meaningful client.id: duplicates in one JVM collide on one MBean, and shared ids across instances make dashboards and the group tool unable to tell them apart.
- [ ] **Troubleshooting Kafka applications**
  <br>Troubleshoot Kafka applications: diagnosing errors, timeouts, rebalancing storms, duplicates, out-of-order records, serialization failures and lag from symptoms, logs and metrics.
  - 📖 Lesson: [Troubleshooting Kafka Applications for CCDAK: Producer Errors and Timeouts, Rebalance Loops, Duplicates, Ordering, Poison Pills, Connect and Streams Failures](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/kafka-troubleshooting-errors-rebalances-lag-ccdak/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
  - Must know: Serializer and metadata problems are found inside send(); a serializer error is thrown by send() itself with no callback, while broker errors and batch expiry arrive through the future and callback, so code needs both a try/catch and a callback.
  - Must know: "Not present in metadata after max.block.ms" usually means the topic or partition does not exist; "Expiring N record(s) … since batch creation" is delivery.timeout.ms, and those records' fate is unknown.

## How to study for CCDAK

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [CCDAK revision notes](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide), free with an account.
2. **Practice straight after reading.** Answer [CCDAK practice questions](https://www.savemycert.com/practice/confluent-certified-developer-for-apache-kafka/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [CCDAK mock exam](https://www.savemycert.com/mocks/confluent-certified-developer-for-apache-kafka/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [CCDAK cheat sheet](https://www.savemycert.com/cheat-sheet/confluent-certified-developer-for-apache-kafka/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked CCDAK questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Confluent Certification for Apache Kafka (CCDAK exam guide and FAQ)](https://www.confluent.io/certification/): the official source (Confluent)
- [CCDAK certification overview](https://www.savemycert.com/certifications/confluent-certified-developer-for-apache-kafka/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide)
- [CCDAK revision notes](https://www.savemycert.com/revision/confluent-certified-developer-for-apache-kafka/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide): every lesson, free with an account
- [CCDAK practice questions](https://www.savemycert.com/practice/confluent-certified-developer-for-apache-kafka/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide): with an explanation on every option
- [CCDAK mock exams](https://www.savemycert.com/mocks/confluent-certified-developer-for-apache-kafka/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [CCDAK cheat sheet](https://www.savemycert.com/cheat-sheet/confluent-certified-developer-for-apache-kafka/?utm_source=github&utm_medium=readme&utm_campaign=ccdak-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Confluent. Confluent Certified Developer for Apache Kafka and CCDAK are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
