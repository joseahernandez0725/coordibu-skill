# Trace without blame, on bitbucket.org/atlassian/atlassian-connect-express (2026-12-15)

HEAD `5ca91b2e5e` (2026-11-24T01:26:16Z), 1782 commits, 506 of them merges. Command: `node eval/measure-bitbucket.ts <clone> atlassian/atlassian-connect-express --api 40`.

## A. The trace alone against `git blame`

33 code files at HEAD outside tests; every non-merge commit that added lines to one of them: 833 pairs (file, commit), 804 with later commits on the file.

- Lines kept by the trace = lines `git blame` gives the commit at HEAD: **745 of 833** (716 of the 804 with later commits).
- When the later commits are a chain (each an ancestor of the next): **196 of 196**. When some were made in parallel: 520 of 608.
- Different: 88, by 1, 2, 3, 4, 5, 6, 8, 9, 11, 15, 17, 62, 143 lines. Of them, 11 would change the warning (some line changed, or none). Blind (a later commit with no diff): 0.

| File | Commit | Later commits | Chain | Written | Trace keeps | Blame gives | Changed | Ignored | Warning differs |
|---|---|---:|---|---:|---:|---:|---:|---:|---|
| `lib/index.js` | `c91a9c6ca5` | 19 | no | 8 | 7 | 8 | 0 | 1 |  |
| `lib/index.js` | `353ae0f034` | 25 | no | 48 | 40 | 41 | 7 | 1 |  |
| `lib/index.js` | `eef588cb84` | 25 | no | 26 | 22 | 14 | 4 | 0 |  |
| `lib/index.js` | `f09d9a1297` | 29 | no | 90 | 53 | 52 | 28 | 9 |  |
| `lib/index.js` | `94ca36bbfb` | 32 | no | 202 | 72 | 80 | 118 | 12 |  |
| `lib/index.js` | `88dc6c7605` | 35 | no | 219 | 12 | 11 | 174 | 33 |  |
| `lib/index.js` | `7d45e2add6` | 80 | no | 6 | 0 | 1 | 5 | 1 |  |
| `lib/index.js` | `25c77ce073` | 97 | no | 12 | 0 | 1 | 6 | 6 |  |
| `lib/index.js` | `530a82b116` | 107 | no | 107 | 7 | 3 | 84 | 16 |  |
| `lib/index.js` | `4c51c23ff5` | 125 | no | 5 | 2 | 3 | 0 | 3 |  |
| `lib/index.js` | `e9207d212c` | 131 | no | 23 | 1 | 0 | 22 | 0 |  |
| `lib/index.js` | `8ba9c39d3c` | 131 | no | 23 | 1 | 0 | 22 | 0 |  |
| `lib/index.js` | `bcb44809af` | 151 | no | 18 | 1 | 0 | 14 | 3 |  |
| `lib/index.js` | `61569ccbec` | 152 | no | 16 | 2 | 1 | 11 | 3 |  |
| `lib/index.js` | `f3b2d7753f` | 167 | no | 8 | 0 | 1 | 8 | 0 |  |
| `lib/index.js` | `a719cbb3b8` | 168 | no | 103 | 1 | 4 | 90 | 12 |  |
| `lib/internal/addon-descriptor.js` | `8d08bd6401` | 10 | no | 5 | 4 | 5 | 1 | 0 | **yes** |
| `lib/internal/addon-descriptor.js` | `88dc6c7605` | 11 | no | 22 | 14 | 15 | 7 | 1 |  |
| `lib/internal/config.js` | `090c449328` | 16 | no | 9 | 1 | 0 | 5 | 3 |  |
| `lib/internal/config.js` | `43cb7e36b3` | 25 | no | 16 | 12 | 15 | 4 | 0 |  |
| `lib/internal/config.js` | `88dc6c7605` | 29 | no | 198 | 138 | 147 | 54 | 6 |  |
| `lib/internal/config.js` | `ee4e5c6350` | 39 | no | 19 | 1 | 2 | 8 | 10 |  |
| `lib/internal/config.js` | `b8571207b6` | 48 | no | 5 | 0 | 2 | 5 | 0 |  |
| `lib/internal/config.js` | `e571281fcf` | 49 | no | 8 | 0 | 1 | 8 | 0 |  |
| `lib/internal/config.js` | `8e475690f8` | 50 | no | 17 | 0 | 1 | 16 | 1 |  |
| `lib/internal/config.js` | `53560c689f` | 69 | no | 9 | 2 | 0 | 3 | 4 |  |
| `lib/internal/config.js` | `c0503f7728` | 71 | no | 1 | 1 | 0 | 0 | 0 | **yes** |
| `lib/internal/config.js` | `25c77ce073` | 72 | no | 7 | 3 | 0 | 3 | 1 |  |
| `lib/internal/config.js` | `34e7394175` | 73 | no | 15 | 0 | 1 | 9 | 6 |  |
| `lib/internal/config.js` | `7b4128aa08` | 75 | no | 90 | 7 | 2 | 60 | 23 |  |
| `lib/internal/config.js` | `bc98b37b15` | 78 | no | 2 | 1 | 0 | 0 | 1 | **yes** |
| `lib/internal/config.js` | `5f7d6922ed` | 80 | no | 11 | 1 | 0 | 9 | 1 |  |
| `lib/internal/config.js` | `b179d4c40c` | 80 | no | 8 | 2 | 0 | 5 | 1 |  |
| `lib/internal/config.js` | `e9753cd828` | 78 | no | 5 | 1 | 0 | 4 | 0 |  |
| `lib/internal/config.js` | `88c5f1b0da` | 79 | no | 20 | 1 | 0 | 18 | 1 |  |
| `lib/internal/config.js` | `e6a025fcef` | 80 | no | 10 | 1 | 0 | 9 | 0 |  |
| `lib/internal/config.js` | `3a280f3a35` | 82 | no | 28 | 2 | 0 | 24 | 2 |  |
| `lib/internal/config.js` | `4ea152f022` | 92 | no | 2 | 1 | 0 | 1 | 0 |  |
| `lib/internal/config.js` | `dcae3603fb` | 89 | no | 1 | 1 | 0 | 0 | 0 | **yes** |
| `lib/internal/config.js` | `8afcb39a36` | 94 | no | 6 | 1 | 0 | 5 | 0 |  |
| `lib/internal/config.js` | `964f36fbbc` | 102 | no | 6 | 4 | 0 | 2 | 0 |  |
| `lib/internal/config.js` | `e441372455` | 103 | no | 6 | 1 | 0 | 3 | 2 |  |
| `lib/internal/config.js` | `b8b46594a5` | 104 | no | 14 | 1 | 0 | 10 | 3 |  |
| `lib/internal/config.js` | `985535712f` | 105 | no | 2 | 1 | 0 | 1 | 0 |  |
| `lib/internal/config.js` | `fd2639d392` | 106 | no | 100 | 2 | 8 | 85 | 13 |  |
| `lib/internal/host-request.js` | `59c128eaa7` | 46 | no | 133 | 0 | 2 | 114 | 19 |  |
| `lib/internal/registration/register-bitbucket.js` | `88dc6c7605` | 6 | no | 213 | 138 | 133 | 70 | 5 |  |
| `lib/internal/registration/register-bitbucket.js` | `e365a56396` | 11 | no | 208 | 35 | 41 | 106 | 67 |  |
| `lib/internal/registration/register-jira-conf.js` | `738613443f` | 21 | no | 24 | 19 | 22 | 5 | 0 |  |
| `lib/internal/registration/register-jira-conf.js` | `8d08bd6401` | 23 | no | 57 | 44 | 49 | 12 | 1 |  |
| `lib/internal/registration/register-jira-conf.js` | `88dc6c7605` | 24 | no | 414 | 245 | 262 | 162 | 7 |  |
| `lib/internal/registration/register-jira-conf.js` | `cd5c6ac9f6` | 29 | no | 7 | 1 | 0 | 1 | 5 |  |
| `lib/internal/registration/register-jira-conf.js` | `2dff23773a` | 33 | no | 112 | 3 | 6 | 80 | 29 |  |
| `lib/internal/registration/register-jira-conf.js` | `e365a56396` | 44 | no | 327 | 29 | 40 | 210 | 88 |  |
| `lib/internal/utils.js` | `88dc6c7605` | 15 | no | 61 | 37 | 34 | 22 | 2 |  |
| `lib/internal/utils.js` | `e6a025fcef` | 21 | no | 55 | 11 | 15 | 18 | 26 |  |
| `lib/middleware/request.js` | `a719cbb3b8` | 50 | no | 47 | 2 | 4 | 45 | 0 |  |
| `lib/middleware/token.js` | `36af764f4c` | 3 | no | 4 | 1 | 2 | 3 | 0 |  |
| `lib/middleware/token.js` | `53560c689f` | 9 | no | 50 | 6 | 7 | 38 | 6 |  |
| `lib/middleware/verify-forge-invocation-token.js` | `8c850aee33` | 5 | no | 9 | 9 | 8 | 0 | 0 | **yes** |
| `lib/middleware/verify-forge-invocation-token.js` | `8d51417d18` | 7 | no | 99 | 81 | 82 | 17 | 1 |  |
| `types/index.d.ts` | `16db19509b` | 15 | no | 11 | 7 | 1 | 4 | 0 |  |
| `types/index.d.ts` | `37f6382a29` | 14 | no | 6 | 0 | 1 | 4 | 2 |  |
| `types/index.d.ts` | `21693620c4` | 15 | no | 13 | 9 | 10 | 4 | 0 |  |
| `types/index.d.ts` | `5e45517c7e` | 19 | no | 22 | 12 | 9 | 9 | 1 |  |
| `types/index.d.ts` | `3f7f852555` | 24 | no | 1 | 0 | 1 | 1 | 0 | **yes** |
| `types/index.d.ts` | `29756ccd80` | 24 | no | 14 | 1 | 5 | 11 | 2 |  |
| `types/index.d.ts` | `e7a4c92943` | 21 | no | 4 | 1 | 0 | 1 | 2 |  |
| `types/index.d.ts` | `5b7d17dc42` | 22 | no | 2 | 2 | 0 | 0 | 0 | **yes** |
| `types/index.d.ts` | `8090518531` | 23 | no | 4 | 4 | 0 | 0 | 0 | **yes** |
| `types/index.d.ts` | `b11aa7d924` | 24 | no | 237 | 148 | 5 | 50 | 39 |  |
| `types/index.d.ts` | `df2e8656a7` | 26 | no | 2 | 0 | 2 | 1 | 1 | **yes** |
| `types/index.d.ts` | `0e4b332517` | 27 | no | 2 | 0 | 1 | 2 | 0 |  |
| `types/index.d.ts` | `9427fd7e6b` | 28 | no | 4 | 0 | 1 | 3 | 1 |  |
| `types/index.d.ts` | `fccc469cd9` | 29 | no | 2 | 0 | 2 | 0 | 2 |  |
| `types/index.d.ts` | `12521c2643` | 30 | no | 2 | 0 | 1 | 1 | 1 | **yes** |
| `types/index.d.ts` | `99c45bdd66` | 31 | no | 13 | 0 | 8 | 10 | 3 |  |
| `types/index.d.ts` | `9882c0a07e` | 33 | no | 6 | 0 | 4 | 6 | 0 |  |
| `types/index.d.ts` | `5f125abbe7` | 34 | no | 6 | 0 | 3 | 5 | 1 |  |
| `types/index.d.ts` | `d2f61bd301` | 35 | no | 11 | 0 | 3 | 11 | 0 |  |
| `types/index.d.ts` | `9d11f96cb7` | 37 | no | 24 | 1 | 16 | 21 | 2 |  |
| `types/index.d.ts` | `70be605aa7` | 41 | no | 13 | 0 | 3 | 9 | 4 |  |
| `types/index.d.ts` | `d24fd5034b` | 42 | no | 5 | 0 | 4 | 3 | 2 | **yes** |
| `types/index.d.ts` | `dc22317b35` | 46 | no | 18 | 1 | 2 | 13 | 4 |  |
| `types/index.d.ts` | `cea1c383b4` | 47 | no | 41 | 1 | 6 | 39 | 1 |  |
| `types/index.d.ts` | `39789f0755` | 49 | no | 15 | 0 | 4 | 10 | 5 |  |
| `types/index.d.ts` | `7f9c17a880` | 52 | no | 25 | 0 | 2 | 19 | 6 |  |
| `types/index.d.ts` | `1b4e959d10` | 53 | no | 162 | 8 | 70 | 106 | 48 |  |

## B. Bitbucket's diff, split as the app does, against git

10 newest non-merge commits: **10 of 10** give the same files and the same +/- lines. Stopped: Bitbucket answered 429 after 10 commits.

