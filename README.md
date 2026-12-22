Final-year Computer Science student at Manipal University Jaipur, graduating July 2027. I build backend systems, mostly in Java and Spring, and then try to make them fall over on purpose. Longer writeups, with the numbers and how they were measured, are on [tanishqchoudhary.vercel.app](https://tanishqchoudhary.vercel.app).

### Projects

- [**Rook**](https://github.com/Tanishq-Choudhary/rook): patches code broken by SDK changes and proves each patch in a sandbox. 56 of 56 on a held-out set, no escaped regressions.
- [**Mercury**](https://github.com/Tanishq-Choudhary/mercury): trade settlement pipeline with a transactional outbox and idempotent consumers. A chaos endpoint stops a live Kafka consumer mid-load; 39,716 trades at 661 a second, every one settled.
- [**Sift**](https://github.com/Tanishq-Choudhary/sift): network anomaly detector that parses packets byte by byte. Two lock-contention fixes found with thread dumps took it from 19,000 to 343,000 packets a second with zero dropped.
- [**Pulse**](https://github.com/Tanishq-Choudhary/pulse): on-call assistant with feedback-based re-ranking. EXPLAIN ANALYZE showed Postgres ignoring the vector index; a two-stage query brought the median from 261 ms to 13.9 ms.

### Open source

Most of my open source time goes into Spring's messaging projects and the H2 database. I look for bugs by running two things that should agree, such as two protocols, or the same query with and without an index, and checking where they don't.

| Project | Fix |
|---|---|
| Spring AMQP | AMQP 1.0 consumers and publishers stayed broken after the broker ended the shared session ([#3819](https://github.com/spring-projects/spring-amqp/pull/3819)); I reported the cause to the driver and deprecated my workaround once its fix shipped ([#3899](https://github.com/spring-projects/spring-amqp/pull/3899)). `AmqpClient` ignored the delivery time and sent messages immediately ([#3982](https://github.com/spring-projects/spring-amqp/pull/3982)). Headers such as `Instant` or an enum made AMQP 1.0 sends fail ([#3935](https://github.com/spring-projects/spring-amqp/pull/3935)). Three settings never reached the publisher connection factory ([#3740](https://github.com/spring-projects/spring-amqp/pull/3740)) |
| Spring Boot | A single `ResourceHandlerRegistrationCustomizer` stopped apps with the resource chain on from starting ([#52871](https://github.com/spring-projects/spring-boot/pull/52871)). Common messages were read as ISO-8859-1 whatever `spring.messages.encoding` said ([#52829](https://github.com/spring-projects/spring-boot/pull/52829)). An invalid AMQP 1.0 host was reported with the previous value ([#52568](https://github.com/spring-projects/spring-boot/pull/52568)) |
| Spring Framework | `RetryPolicy` ([#37596](https://github.com/spring-projects/spring-framework/pull/37596)) and `HandlerTypePredicate` ([#37599](https://github.com/spring-projects/spring-framework/pull/37599)) changed behaviour when their builder was reused after `build()` |
| Spring for Apache Kafka | One share-group listener (Kafka queues) moved every listener container to startup phase 0, and apps with a custom phase failed to start ([#5049](https://github.com/spring-projects/spring-kafka/pull/5049)) |
| Spring Integration | The PostgreSQL subscribable channel retried a failed message by default ([#11566](https://github.com/spring-projects/spring-integration/pull/11566)) |
| H2 Database | Queries that returned wrong rows without an error: `= ALL (subquery)` with an index and an empty subquery ([#4657](https://github.com/h2database/h2database/pull/4657)), duplicates from `INTERSECT` ([#4632](https://github.com/h2database/h2database/pull/4632)), `USING` and `NATURAL` joins in longer join chains ([#4590](https://github.com/h2database/h2database/pull/4590), [#4624](https://github.com/h2database/h2database/pull/4624)), `LIKE` after one bad pattern ([#4642](https://github.com/h2database/h2database/pull/4642)), window functions in `WHERE` and `HAVING` ([#4487](https://github.com/h2database/h2database/pull/4487)) |
| Guava | Entries of a filtered multimap accepted `setValue` with a value the filter rejects ([#8781](https://github.com/google/guava/pull/8781), landed as [37535d73f](https://github.com/google/guava/commit/37535d73f)) |
| Apache SkyWalking | Redis and Elasticsearch metrics that showed 0, 1 or `Long.MAX_VALUE` instead of the real value ([#14258](https://github.com/apache/skywalking/pull/14258), [#14314](https://github.com/apache/skywalking/pull/14314), [#14325](https://github.com/apache/skywalking/pull/14325)) |
| Haystack | Agent context compaction dropped the reminders that hooks add ([#13479](https://github.com/deepset-ai/haystack/pull/13479)). Calls to unknown tools never finished in streaming UIs ([#14202](https://github.com/deepset-ai/haystack/pull/14202)) |
| Kiwix for Android | ZIM files in new or moved folders weren't picked up ([#5377](https://github.com/kiwix/kiwix-android/pull/5377), with a maintainer). Files with an uppercase extension couldn't be deleted ([#5335](https://github.com/kiwix/kiwix-android/pull/5335)) |
| Prometheus client_java | Created and scrape timestamps missing from the protobuf format ([#2709](https://github.com/prometheus/client_java/pull/2709), [#2718](https://github.com/prometheus/client_java/pull/2718)). Per-metric settings ignored for names with uppercase letters ([#2588](https://github.com/prometheus/client_java/pull/2588)) |
| node-redis | Binary stream names corrupted on RESP3 ([#3540](https://github.com/redis/node-redis/pull/3540)), `ARINFO FULL` averages returned as strings on RESP2 ([#3550](https://github.com/redis/node-redis/pull/3550)), Buffer attributes mangled by `vSetAttr` ([#3552](https://github.com/redis/node-redis/pull/3552)) |
| redis-py | Internal labels leaked into `TS.MRANGE` results ([#4665](https://github.com/redis/redis-py/pull/4665)) |
| Locust | `PostgresUser` never committed, so one failed query failed all later ones ([#3580](https://github.com/locustio/locust/pull/3580)). Rejected MQTT 5 subscriptions counted as successes ([#3581](https://github.com/locustio/locust/pull/3581)), and every MQTT 5 disconnect raised a `TypeError` ([#3582](https://github.com/locustio/locust/pull/3582)) |
| pgAdmin 4 | The Properties dialog failed for parameters whose value contains `=` ([#10811](https://github.com/pgadmin-org/pgadmin4/pull/10811)) |
| Feast | Materializing Map features from Arrow map columns failed with a `TypeError` ([#7194](https://github.com/feast-dev/feast/pull/7194)) |
| Eclipse SW360 | Requests with `allDetails=1` filled the summary cache with full details ([#4766](https://github.com/eclipse-sw360/sw360/pull/4766)) |
| OWASP ZAP | The Loosely Scoped Cookie rule crashed and raised no alert when another cookie came first ([#7934](https://github.com/zaproxy/zap-extensions/pull/7934)) |
| Checkstyle | Moved five XPath regression test classes to the inline config parser ([#22302](https://github.com/checkstyle/checkstyle/pull/22302)) |

### Contact

[Resume and writeups](https://tanishqchoudhary.vercel.app) | tanishqchoudhary007@gmail.com
