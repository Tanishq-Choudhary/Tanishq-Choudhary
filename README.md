Final-year Computer Science student at Manipal University Jaipur, graduating July 2027. I build backend systems, mostly in Java and Spring, and then try to make them fall over on purpose. Longer writeups, with the numbers and how they were measured, are on [tanishqchoudhary.vercel.app](https://tanishqchoudhary.vercel.app).

### Projects

- [**Rook**](https://github.com/Tanishq-Choudhary/rook): patches code broken by SDK changes and proves each patch in a sandbox. 56 of 56 on a held-out set, no escaped regressions.
- [**Mercury**](https://github.com/Tanishq-Choudhary/mercury): trade settlement pipeline with a transactional outbox and idempotent consumers. A chaos endpoint stops a live Kafka consumer mid-load; 39,716 trades at 661 a second, every one settled.
- [**Sift**](https://github.com/Tanishq-Choudhary/sift): network anomaly detector that parses packets byte by byte. Two lock-contention fixes found with thread dumps took it from 19,000 to 343,000 packets a second with zero dropped.
- [**Pulse**](https://github.com/Tanishq-Choudhary/pulse): on-call assistant with feedback-based re-ranking. EXPLAIN ANALYZE showed Postgres ignoring the vector index; a two-stage query brought the median from 261 ms to 13.9 ms.

### Open source

29 merged pull requests in 19 projects since October 2026. Most started as a bug I reproduced with a failing test first.

| Project | Fix |
|---|---|
| Spring Boot | A single `ResourceHandlerRegistrationCustomizer` made apps with the resource chain on fail to start ([#52871](https://github.com/spring-projects/spring-boot/pull/52871)). Common messages were read as ISO-8859-1 instead of `spring.messages.encoding` ([#52829](https://github.com/spring-projects/spring-boot/pull/52829)). The AMQP 1.0 host check reported the previous value and a property that doesn't exist ([#52568](https://github.com/spring-projects/spring-boot/pull/52568)) |
| Spring Framework | `RetryPolicy` ([#37596](https://github.com/spring-projects/spring-framework/pull/37596)) and `HandlerTypePredicate` ([#37599](https://github.com/spring-projects/spring-framework/pull/37599)) changed behaviour when their builder was reused after `build()` |
| Guava | Entries of a filtered multimap accepted `setValue` with a value the filter rejects ([#8781](https://github.com/google/guava/pull/8781), landed as [37535d73f](https://github.com/google/guava/commit/37535d73f)) |
| Spring for Apache Kafka | One share-group listener (Kafka queues) moved every listener container to startup phase 0, and apps with a custom phase failed to start; backported to 4.1.x and 4.0.x ([#5049](https://github.com/spring-projects/spring-kafka/pull/5049)) |
| Spring AMQP | AMQP 1.0 session recovery when the broker ends the shared session ([#3819](https://github.com/spring-projects/spring-amqp/pull/3819)), then its deprecation once the driver fix I reported shipped ([#3899](https://github.com/spring-projects/spring-amqp/pull/3899)). Publisher connection factory settings that were never applied ([#3740](https://github.com/spring-projects/spring-amqp/pull/3740)) |
| Spring Integration | The PostgreSQL subscribable channel retried a failed message by default; backported to 7.1.x and 7.0.x ([#11566](https://github.com/spring-projects/spring-integration/pull/11566)) |
| Apache SkyWalking | The Redis "Avg Command Time" metric showed about 0 for every command ([#14258](https://github.com/apache/skywalking/pull/14258)) |
| Haystack | `SlidingWindowCompactor` removed the system reminders hooks add to an Agent run ([#13479](https://github.com/deepset-ai/haystack/pull/13479)) |
| H2 Database | Window functions in `WHERE` or `HAVING` returned no rows ([#4487](https://github.com/h2database/h2database/pull/4487)). `RIGHT JOIN ... USING` after an earlier join compared the wrong column ([#4590](https://github.com/h2database/h2database/pull/4590)) |
| Kiwix for Android | ZIM files with an uppercase or mixed-case extension were listed but could not be deleted ([#5335](https://github.com/kiwix/kiwix-android/pull/5335)) |
| pgAdmin 4 | The Properties dialog failed for parameters whose value contains `=` ([#10811](https://github.com/pgadmin-org/pgadmin4/pull/10811)) |
| Feast | Materializing Map features from Arrow map columns failed with a `TypeError` ([#7194](https://github.com/feast-dev/feast/pull/7194)) |
| Eclipse SW360 | Requests with `allDetails=1` filled the summary cache with full details ([#4766](https://github.com/eclipse-sw360/sw360/pull/4766)) |
| OWASP ZAP | The Loosely Scoped Cookie rule crashed and raised no alert when another cookie came first ([#7934](https://github.com/zaproxy/zap-extensions/pull/7934)) |
| redis-py | `TS.MRANGE` responses leaked internal labels into the series labels ([#4665](https://github.com/redis/redis-py/pull/4665)) |
| node-redis | Binary stream names corrupted by RESP3 `XREAD` ([#3540](https://github.com/redis/node-redis/pull/3540)), `ARINFO FULL` averages returned as strings on RESP2 ([#3550](https://github.com/redis/node-redis/pull/3550)), Buffer attributes mangled by `vSetAttr` ([#3552](https://github.com/redis/node-redis/pull/3552)) |
| Prometheus client_java | Metric-specific properties lost the case of the metric name ([#2588](https://github.com/prometheus/client_java/pull/2588)) |
| Locust | `PostgresUser` never committed, so one failed query failed all later ones ([#3580](https://github.com/locustio/locust/pull/3580)). Rejected MQTT 5 subscriptions counted as successes ([#3581](https://github.com/locustio/locust/pull/3581)), and every MQTT 5 disconnect raised a `TypeError` ([#3582](https://github.com/locustio/locust/pull/3582)) |
| Checkstyle | Moved five XPath regression test classes to the inline config parser ([#22302](https://github.com/checkstyle/checkstyle/pull/22302)) |

### Elsewhere

[Resume and writeups](https://tanishqchoudhary.vercel.app) | tanishqchoudhary007@gmail.com
