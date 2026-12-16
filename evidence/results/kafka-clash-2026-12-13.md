# Apache Kafka open pull requests, measured 2026-12-13

- trunk: `9d0410b774e04eec82bcb159b97581b17ffaf2c4`
- Open pull requests to trunk updated since 2026-11-13: 451; with a merge base in the clone: **399**
  (52 older than the clone's history were left out)
- Script: `node eval/measure-kafka-clash.ts <kafka clone> --since 2026-11-13` (core's `clashByLine`)

| Warn when | Pairs of pull requests | Pull requests involved |
|---|---:|---:|
| they share a file | 1223 | 327 |
| **they change the same lines (CoordiBu)** | **114** | 131 |

| | git conflicts | git merges cleanly |
|---|---:|---:|
| CoordiBu: clash | 106 | 8 |
| CoordiBu: no clash | 140 | 969 |

Pairs from the same trunk commit: 20 of 1223; for the others the older pull request was carried to
the newer base, and 897 hunks that trunk itself had changed were left out (a clash with trunk, not between the
pull requests). Git's conflicts that CoordiBu does not report are mostly those, plus changes on neighbouring lines,
which CoordiBu does not call a clash by design.
