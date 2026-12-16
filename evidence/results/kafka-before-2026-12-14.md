# Apache Kafka: what to know before starting, measured 2026-12-14

- History: 842 KAFKA issues resolved as Fixed since 2026-04-01; with one commit and .java/.scala files outside
  /test/ in the clone (trunk `9d0410b774`): **426**
- Predicted: the 100 most recent, each from the items resolved before it (326 to
  425 items of history)
- Script: `node eval/measure-kafka-before.ts <kafka clone> --from 2026-04-01 --test 100 --items 10` (core's `beforeStarting`)

| | At least one right file in the first 5 | … in the first 10 | Share of its files in the first 10 |
|---|---:|---:|---:|
| **CoordiBu (similar Done items)** | **39%** | **43%** | **34%** |
| Baseline (files changed most often) | 20% | 25% | 17% |
| No suggestion at all (no similar item) | 0 of 100 | | |
