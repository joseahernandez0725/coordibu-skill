# Apache Kafka: what to know before starting, held out, measured 2026-12-14

- History: 842 KAFKA issues resolved as Fixed since 2026-04-01; with one commit and .java/.scala files outside
  /test/ in the clone (trunk `9d0410b774`): **426**
- Choosing: the number of similar items, on the 126 items resolved from 2026-08-01 to 2026-11-01:
  3 → 36%, 5 → 40%, 10 → 39%, 20 → 43% (right file in the first 10); chosen: **20**
- Measured: the 139 items resolved since 2026-11-01, none of them used to choose, each from the items resolved
  before it
- Script: `node eval/measure-kafka-before.ts <kafka clone> --from 2026-04-01 --split 2026-11-01 --tune-from 2026-08-01`

| | At least one right file in the first 5 | … in the first 10 | Share of its files in the first 10 |
|---|---:|---:|---:|
| **CoordiBu (similar Done items)** | **42%** | **46%** | **35%** |
| Baseline (files changed most often) | 20% | 24% | 15% |
| No suggestion at all (no similar item) | 0 of 139 | | |
