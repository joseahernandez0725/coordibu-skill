# What CoordiBu's claims rest on

One page for judges and for the submission: each claim, the number behind it, the day it was measured, how to repeat
it, and what it does not show. The details of every run are in [`results/`](results/).
The measurements are on Apache Kafka (public Jira and GitHub) and, for Bitbucket, on atlassian-connect-express, with
the same `core/` code the Forge app runs; both keep moving, so a later run can give other numbers.

Summary as of 2026-12-15:

| Claim | Number | Measured | Run |
|---|---|---|---|
| Warning by line, not by file, flags far fewer Done items | **9 of 46** issues by line, against 35 of 46 by file | 2026-12-13 | `results/kafka-2026-12-13.md` |
| A line clash between two open pull requests is a real conflict | **108 of 116** pairs (93%) also conflict in `git merge-tree` | 2026-12-13 | `results/kafka-clash-2026-12-13-bases.md` |
| Line clashes are few among pairs sharing a file | **116 of 1223** pairs | 2026-12-13 | same run |
| Meaning clashes (one changes a declaration, the other adds uses) are rare and mostly real | **46 of 79800** pairs; about 9 of 12 read at random look real | 2026-12-13 | `results/kafka-meaning-2026-12-13.md` |
| Before starting, CoordiBu names a right file | **46%** in its first 10, against 24% for the files changed most often | 2026-12-14 | `results/kafka-before-heldout-2026-12-14.md` |
| On Bitbucket (no blame), the trace alone gives `git blame`'s lines when the later commits are a chain | **196 of 196** pairs; 745 of 833 in all, 11 with another warning | 2026-12-15 | `results/bitbucket-atlassian-connect-express-2026-12-15.md` |
| On Bitbucket, the app's check against the diff from Done to HEAD catches a wrong "Code as Done" | **7 of 8**, with 3 false alarms in 1493 file verdicts | 2026-12-15 | `docs/stages/STAGE_26-bitbucket-check-trace-diff.md` (script not kept) |

## 1. Done work items: by line, not by file

Of 46 KAFKA issues resolved from 2026-08-13 to 2026-10-28 (one commit each), 35 had a file changed after Done, 11
had one of their own written lines changed by `git blame`, and **9** once formatting, whitespace and comments are not
counted. In all 46 the line-by-line trace through later patches agreed with blame. The worked example in the tests,
KAFKA-14302: StoreChangelogReader, 2 of 43 written lines changed by `65566690ca` (lines 804 and 809);
ProcessorStateManager, 2 of 28 by `5434bed22a`.

Repeat: `node eval/measure-kafka.ts <kafka clone> --from 2026-08-13 --to 2026-10-28`.

Does not show: that the 9 changes made the issues untrue. CoordiBu shows the commit and the line before and after;
a person decides.

## 2. Work in progress: clashes on the same lines

Of 399 open pull requests to trunk (updated since 2026-11-13), 1223 pairs share a file and **116** change the same
lines; git conflicts on **108** of those (93%). Pull requests that start from different trunk commits are compared by
carrying the older one through trunk's changes between the two; lines trunk itself changed are left out (749 runs in
151 pairs), because that clash is with trunk.

Repeat: `node eval/measure-kafka-clash.ts <kafka clone>` (needs `gh` signed in).

Does not show: the 138 pairs git conflicts on and CoordiBu does not report, mostly clashes with trunk and changes on
neighbouring lines, which CoordiBu does not call a clash by design. Git merges 8 of CoordiBu's 116 cleanly.

## 3. Meaning clashes

Of 79800 pairs among 400 open pull requests, **46** (53 pull requests) have one changing or removing a method,
constructor or class that the other adds code to use, for example #22669 moving `RaftClientTestContext.Builder` to
its own file while #22618 and #22111 add `new RaftClientTestContext.Builder(…)`. Matching names alone gave 1212.

Repeat: `node eval/measure-kafka-meaning.ts <kafka clone>`.

Does not show: precision measured by a person. The 12 pairs were read by Claude, not by a person; calls through an
instance in another file, and uses already in the other work's untouched code, are not seen. It is a heads-up, not a
compiler.

## 4. What to know before starting

From the words of a new work item, CoordiBu sums the files of the 20 most similar Done items. The number of similar
items was chosen on the 126 issues resolved from August to October 2026 and then measured only on the **139**
resolved in November and December, none used to choose: a right file among the first 5 for 42%, among the first 10
for **46%**, and 35% of each issue's files in the first 10; the files changed most often give 20%, 24% and 15%.

Repeat: `node eval/measure-kafka-before.ts <kafka clone> --split 2026-11-01 --tune-from 2026-08-01`.

Does not show: 54% of the time no right file is in the first 10. One project only; issues with one commit only.

## 5. Bitbucket: the trace without blame

Bitbucket has no blame, so there CoordiBu follows the Done commit's lines through the later patches only. On
bitbucket.org/atlassian/atlassian-connect-express (1782 commits, 506 of them merges), for each of the 33 code files
outside tests and each commit that added lines to it, 833 pairs: the trace keeps the lines `git blame` gives that
commit at HEAD in **745**. When the later commits are a chain, each an ancestor of the next, it agrees in **196 of
196**. All 88 differences are in pairs where some later commits were made on parallel branches: core applies their
patches in date order, though they were not written one on top of the other, and changes made while resolving a merge
are in no patch. 77 of the 88 still give the same warning; **11** (1.3% of 833) would not: 5 warn where blame finds no
change and 6 the other way round. Bitbucket's own diff, split per file as the app does, gave git's files and lines in
10 of 10 commits (an earlier run that day, whose file was overwritten, reached 30 of 30); anonymous calls were then
refused (429).

Repeat: `node eval/measure-bitbucket.ts <clone of atlassian-connect-express> atlassian/atlassian-connect-express`.

The check that came out of it (STAGE_26, `app/src/history/head-check.ts`): on GitHub, blame catches the drift
(`blame-mismatch`); on Bitbucket, when the trace says nothing changed, the app asks Bitbucket for the file's diff from
the Done commit to HEAD, and the Done lines it removes, beyond those the trace found reformatted, count as not
followed (`unknown`), so the view does not say "Code as Done". Measured by the Windows machine against `git blame` on
atlassian-connect-express and atlassian-connect-spring-boot, 1493 file verdicts: 8 said "as Done" when blame says
changed, the case where a person would trust a wrong answer; the check catches **7 of the 8** (6 of 7 and 1 of 1),
with **3** false alarms. It uses git's default diff, the one Bitbucket gives; with git's histogram diff it caught all
8, but Bitbucket does not let the caller choose.

Does not show: Bitbucket inside Forge (the app's reader was not called here, only its diff splitter, core and, on
the Windows machine, the check). The 2 verdicts of the 1493 that say changed when blame says nothing changed are not
caught: a person reads the lines and marks "Still true". The STAGE_26 figures come from scripts kept on the Windows
machine, not in `eval/`, so they cannot be repeated from the repository yet.

## Limits that apply to all

- One open-source project, Kafka (Java and Scala), plus the sample repository and, for Bitbucket only, two
  Atlassian projects (JavaScript and Java). The noise rules know comments for
  C-like and `#`-comment languages by file extension; other files count every change.
- GitHub lists at most 300 files when comparing two commits. The app then says only the first 300 were compared;
  between two bases it reads trunk's commits one by one instead, at most 15. A commit file without a patch (too
  large, or binary) is reported as not read, never as unchanged.
- A work item is linked to its code through Teamwork Graph, or else its key in commit messages; work linked by
  neither is not seen.

## Tests

- `core/`: 81 tests (`cd core && npm test`), no network. Kafka fixtures (KAFKA-14302, a real clash between #23703 and
  #24657 at line 747 `metrics.close();`) and the sample repository's expected verdicts are fixed in the tests.
- `app/`: 52 tests and `tsc` with no errors (`cd app && npm test`), on `main` 0ad3b5d (2026-12-15).
