# KAFKA: Done issues whose commit was reverted, measured 2026-12-17

- KAFKA HEAD: `aa4f37cdecf52d5159e720f919bd6d5931765b96` (2026-12-16T14:12:26-08:00)
- Reverts: commits since 2021-01-01 whose subject starts with `Revert "`, that say which commit they revert and name a
  KAFKA key: **22**, for 20 issues
- Script: `node eval/measure-reverts.ts <clone> --project KAFKA --since 2021-01-01` (core's `staleFile`)

| Issues | Count |
|---|---:|
| **reverted after Done, still Done, one commit up to Done, with code** | **1** |
| of those, flagged by CoordiBu with the revert among the commits it names | **1 of 1** |
| flagged, but only by other commits | 0 |
| missed (no line counted as changed) | 0 |
| left out: not Done in Jira now (reopened, or never done) | 5 |
| left out: reverted before Done (the app takes commits up to Done) | 11 |
| left out: not exactly one commit up to Done, or it is not the reverted one | 1 |
| left out: no .java/.scala line outside /test/ | 2 |

| Issue | Status | Done | Reverted | Relanded | CoordiBu | Lines changed / written |
|---|---|---|---|---|---|---|
| [KAFKA-21252](https://issues.apache.org/jira/browse/KAFKA-21252) NewPartitions#increaseTo no longer follows partition 0’s replication factor in KRaft mode | Resolved | 2026-11-17 | [2c620cd268](https://github.com/apache/kafka/commit/2c620cd26873d916778aefcb8fc9b9b3d294d04b) 2026-11-13 | no | reverted before Done |  |
| [KAFKA-19028](https://issues.apache.org/jira/browse/KAFKA-19028) AlterConfigPolicy with OpType.DELETE : inconsistent behavior between TOPIC and BROKER resource | Resolved | 2026-09-24 | [29092d5f8f](https://github.com/apache/kafka/commit/29092d5f8f28a8a45c66a555f7b214a73558752f) 2026-09-23 | no | reverted before Done |  |
| [KAFKA-20617](https://issues.apache.org/jira/browse/KAFKA-20617) kafka-storage.sh should disallow invalid cluster ids | Resolved | 2026-06-12 | [cf5d63e7dc](https://github.com/apache/kafka/commit/cf5d63e7dc419736713370cf4a67384dc32be6cf) 2026-06-12 | no | reverted before Done |  |
| [KAFKA-13499](https://issues.apache.org/jira/browse/KAFKA-13499) Avoid restoring outdated records | Resolved | 2026-05-04 | [402cb65ef1](https://github.com/apache/kafka/commit/402cb65ef1b16de5da328de2696e244ab48d809c) 2026-04-14 | no | reverted before Done |  |
| [KAFKA-18887](https://issues.apache.org/jira/browse/KAFKA-18887) Implement Admin API extensions beyond list/describe group (delete group, offset-related APIs) | Resolved | 2025-03-05 | [d86cb59790](https://github.com/apache/kafka/commit/d86cb597902d32ce83f27d65b60df6700cb7a61d) 2025-03-05 | yes | flagged by the revert | 194 / 558 |
| [KAFKA-17182](https://issues.apache.org/jira/browse/KAFKA-17182) Consumer fetch sessions are evicted too quickly with AsyncKafkaConsumer | Resolved | 2025-02-13 | [7920fadbb5](https://github.com/apache/kafka/commit/7920fadbb586a9430ce1a45936d6bbd1555baa2d) 2025-01-31 | no | reverted before Done |  |
| [KAFKA-18034](https://issues.apache.org/jira/browse/KAFKA-18034) CommitRequestManager should fail pending requests on fatal coordinator errors | Resolved | 2025-01-30 | [f3a93551fa](https://github.com/apache/kafka/commit/f3a93551faaf20b20b41289ce2d69e4815fbe42b) 2025-01-15 | no | reverted before Done |  |
| [KAFKA-16275](https://issues.apache.org/jira/browse/KAFKA-16275) Update kraft_upgrade_test.py to support KIP-848’s group protocol config | Resolved | 2024-04-03 | [a599b89fe0](https://github.com/apache/kafka/commit/a599b89fe0fd167498cef864aa1d1ae3dfaa2c4a) 2024-06-25 | no | no code file | 0 / 0 |
| [KAFKA-16448](https://issues.apache.org/jira/browse/KAFKA-16448) Add Kafka Streams exception handler for exceptions occuring during processing (KIP-1033) | Resolved | 2024-07-31 | [76d1f18e42](https://github.com/apache/kafka/commit/76d1f18e42d3123438e9d3a91bd89d119bbbb785) 2024-05-31 | no | reverted before Done |  |
| [KAFKA-16101](https://issues.apache.org/jira/browse/KAFKA-16101) KRaft migration rollback documentation is incorrect | Resolved | 2024-01-31 | [b8ad609541](https://github.com/apache/kafka/commit/b8ad609541bb8b224d16ce832a08f51017002bc1) 2024-02-01 | no | not one commit up to Done |  |
| [KAFKA-15764](https://issues.apache.org/jira/browse/KAFKA-15764) Missing tests for transactions | Open |  | [7aade70cc6](https://github.com/apache/kafka/commit/7aade70cc69657c3a6f0d4ebdbbdaa8a4648cd52) 2023-12-18 | no | not Done now |  |
| [KAFKA-15661](https://issues.apache.org/jira/browse/KAFKA-15661) KIP-951: Server side and protocol changes | Resolved | 2023-11-27 | [b1d83e2b04](https://github.com/apache/kafka/commit/b1d83e2b04c92cebb5687c55ef2797186dbd0cf2) 2023-11-16 | no | reverted before Done |  |
| [KAFKA-14908](https://issues.apache.org/jira/browse/KAFKA-14908) Sporadic "Address already in use" when starting kafka cluster embedded within tests | Reopened |  | [2ee770ac7e](https://github.com/apache/kafka/commit/2ee770ac7e576c85a911ccb307339be3d58a8942) 2023-04-20 | no | not Done now |  |
| [KAFKA-14318](https://issues.apache.org/jira/browse/KAFKA-14318) KIP-878: Autoscaling for Statically Partitioned Streams | Reopened |  | [c958d8719d](https://github.com/apache/kafka/commit/c958d8719dc2588bd27958b54a65dea514808796) 2023-04-14 | no | not Done now |  |
| [KAFKA-14371](https://issues.apache.org/jira/browse/KAFKA-14371) quorum-state file contains empty/unused clusterId field | Reopened |  | [c13b49f2d1](https://github.com/apache/kafka/commit/c13b49f2d1e80b69e4e86aa4a3c24aa3d0280adf) 2023-03-06 | no | not Done now |  |
| [KAFKA-13891](https://issues.apache.org/jira/browse/KAFKA-13891) sync group failed with rebalanceInProgress error cause rebalance many rounds in coopeartive | Resolved | 2023-05-03 | [fcab5fb888](https://github.com/apache/kafka/commit/fcab5fb888297957da255451f0d048d0efd9ad91) 2022-11-05 | no | reverted before Done |  |
| [KAFKA-12887](https://issues.apache.org/jira/browse/KAFKA-12887) Do not trigger user-customized ExceptionalHandler for RTE | Reopened |  | [188b2bf280](https://github.com/apache/kafka/commit/188b2bf2802c2bc5900a286a9ef023daaeb08c21) 2022-07-19 | no | not Done now |  |
| [KAFKA-7077](https://issues.apache.org/jira/browse/KAFKA-7077) KIP-318: Make Kafka Connect Source idempotent | Resolved | 2022-03-18 | [b60f4464ac](https://github.com/apache/kafka/commit/b60f4464acaa540de75ef2fc83a911d4ff6a8786) 2022-03-22 | no | no code file | 0 / 0 |
| [KAFKA-13542](https://issues.apache.org/jira/browse/KAFKA-13542) Utilize the new Consumer#enforceRebalance(reason) API in Streams | Resolved | 2022-04-13 | [4d5a28973f](https://github.com/apache/kafka/commit/4d5a28973f96492215531520b34737d529d8fd8b) 2022-03-10 | no | reverted before Done |  |
| [KAFKA-13152](https://issues.apache.org/jira/browse/KAFKA-13152) Replace "buffered.records.per.partition" & "cache.max.bytes.buffering" with "{statestore.cache}/{input.buffer} | Resolved | 2026-12-04 | [67cf187603](https://github.com/apache/kafka/commit/67cf187603f54ba4f53f0b9eb93b269430f829db) 2022-02-01 | no | reverted before Done |  |
