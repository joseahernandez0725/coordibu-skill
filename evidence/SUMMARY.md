# What CoordiBu's claims rest on

One page for judges and for the submission: each claim, the number behind it, the day it was measured, how to repeat
it, and what it does not show. The details of every run are in [`results/`](results/) and the labelled reviews in [`review/`](review/).
The measurements are on Apache Kafka (public Jira and GitHub) and, for Bitbucket, on atlassian-connect-express, with
the same `core/` code the Forge app runs; both keep moving, so a later run can give other numbers.

Summary as of 2026-12-15:

| Claim | Number | Measured | Run |
|---|---|---|---|
| Warning by line, not by file, flags far fewer Done items | **9 of 46** issues by line, against 35 of 46 by file | 2026-12-13 | `results/kafka-2026-12-13.md` |
| Of those 9, how many changed what the issue promised, by a person | **1 of 9** (KAFKA-20998); the other 8 are refactors, renames or moves. Labelled by José with Claude as a second opinion, frozen with SHA-256 `6c6890b2…` | 2026-12-16 | `review/kafka-9.md` |
| A line clash between two open pull requests is a real conflict | **108 of 116** pairs (93%) also conflict in `git merge-tree` | 2026-12-13 | `results/kafka-clash-2026-12-13-bases.md` |
| Line clashes are few among pairs sharing a file | **116 of 1223** pairs | 2026-12-13 | same run |
| Meaning clashes (one changes a declaration, the other adds uses) are rare and mostly real | **46 of 79800** pairs; about 9 of 12 read at random look real | 2026-12-13 | `results/kafka-meaning-2026-12-13.md` |
| Before starting, CoordiBu names a right file | **46%** in its first 10, against 24% for the files changed most often | 2026-12-14 | `results/kafka-before-heldout-2026-12-14.md` |
| On Bitbucket (no blame), the trace alone gives `git blame`'s lines when the later commits are a chain | **196 of 196** pairs; 745 of 833 in all, 11 with another warning | 2026-12-15 | `results/bitbucket-atlassian-connect-express-2026-12-15.md` |
| On Bitbucket, the app's check against the diff from Done to HEAD catches a wrong "Code as Done" | **7 of 8**, with 3 false alarms in 1493 file verdicts | 2026-12-15 | `docs/stages/STAGE_26-bitbucket-check-trace-diff.md` (script not kept) |
| Done issues whose commit was reverted later are flagged, with the revert named (what CoordiBu misses) | **4 of 4** (Kafka 1 of 1 since 2021, Flink 3 of 3 since 2023) | 2026-12-17 | `results/kafka-reverts-2026-12-17.md`, `results/flink-reverts-2026-12-17.md` |
| The same rules on another project, Apache Flink, not tuned for it | **8 of 24** issues by line, against 15 of 24 by file | 2026-12-17 | `results/flink-2026-12-17.md` |

## 1. Done work items: by line, not by file

Of 46 KAFKA issues resolved from 2026-08-13 to 2026-10-28 (one commit each), 35 had a file changed after Done, 11
had one of their own written lines changed by `git blame`, and **9** once formatting, whitespace and comments are not
counted. In all 46 the line-by-line trace through later patches agreed with blame. The worked example in the tests,
KAFKA-14302: StoreChangelogReader, 2 of 43 written lines changed by `65566690ca` (lines 804 and 809);
ProcessorStateManager, 2 of 28 by `5434bed22a`.

Repeat: `node eval/measure-kafka.ts <kafka clone> --from 2026-08-13 --to 2026-10-28`. The issue set depends on how
deep the clone is: the 2026-12-13 run used a clone from 2026-07-01. Run again on 2026-12-17 at the same Kafka HEAD
with a clone from 2021, it gives 47 issues: the same 9 flagged, with the same changed lines each, and one more issue,
KAFKA-20691, whose commit is older than July and which nothing changed later.

Does not show by itself that the 9 changes made the issues untrue. CoordiBu shows the commit and the line before and
after; a person decides.

**What a person decided (2026-12-16).** All 9 warnings were real line changes. Read against what each issue promised,
**1 of 9** changed it: KAFKA-20998 ("Add HA task assignor", Done 2026-10-01) wrote a round-robin placement of active
tasks; 12 days later KAFKA-21194, another sub-task of the same parent KAFKA-20116, replaced it with the Sainte-Laguë
method. It was planned work, but nothing on KAFKA-20998 says so: its description no longer matches the code, and only
the lines show it. The other 8 were the same refactor continued, renames, a switch rewritten as a switch expression,
OpenAPI annotations, a log prefix, and code moved to another method. The labels and their reasons are in
[`review/kafka-9.md`](review/kafka-9.md), made by José with Claude as a second opinion (said in the file), and frozen
before any comparison: `sha256sum eval/review/kafka-9.md` gives
`6c6890b2855c37a5898c987a25970ac0a940fc32d91862d5787b0eb47750b468`.

What it means: CoordiBu triages and a person decides. Had it reopened work items by itself, it would have been wrong 8
times in 9; each of the 8 takes seconds to clear with **Still true**. Nine warnings are too few to state a precision
for other projects.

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

## 6. What CoordiBu misses: reverted Done issues

A revert undoes an issue's commit: a truth nobody has to judge. Of the commits whose subject starts with `Revert "`,
that say which commit they revert and name an issue key, the issues still Done in Jira, reverted after their Done
date, with exactly one commit up to Done and code in it: Kafka (since 2021-01-01) **1**, Flink (since 2023-01-01)
**3**. CoordiBu flags all **4**, each with the revert among the commits it names. Most reverts are left out, and the
reports say why: reverted before Done (29: the work was undone and landed again before the issue closed), not Done in
Jira any more (10), not one commit up to Done (8), no .java/.scala code (4).

Repeat: `node eval/measure-reverts.ts <clone> --project KAFKA --since 2021-01-01` (and `--project FLINK --since
2023-01-01`), with a clone that deep.

Does not show: a recall in general. Four cases is very few, and a revert removes every line, the easiest change to
see. It shows that the clearest misses do not happen.

## 7. Another project: Apache Flink

The Kafka measurement on Apache Flink, with the same selection and the same rules, not tuned for Flink: of 24 FLINK
issues resolved from 2026-08-13 to 2026-10-28 with one commit, 15 had a file changed after Done and **8** had one of
their own lines changed once formatting, whitespace and comments are not counted. The same shape as Kafka (35 and 9 of
46). The 8, with every changed line, are in [`review/flink-8.md`](review/flink-8.md) with an empty label table, for a
person to label as the Kafka 9 were.

Repeat: `node eval/measure-apache.ts <flink clone> --project FLINK --from 2026-08-13 --to 2026-10-28` (clone with
`--shallow-since=2023-01-01`: one of the 24 issues has its commit in 2025).

Does not show yet: how many of the 8 changed what the issue promised. Until a person labels them, nothing is said.

## 8. Labelling changes that look harmless (in-sample)

CoordiBu labels a changed block "probably harmless" when it only moved within the commit, only renamed identifiers,
only changed a log message, or rewrote a Java switch in the other syntax (`core/src/likely.ts`). The label never
changes the count: the lines are still changed, and a person still decides. On the 9 Kafka warnings it labels 13 of 95
changed lines, folds none of the 9 issues, and does not label KAFKA-20998, the one a person found changed. On Flink's
8 it labels 5 lines and folds none. The rules were written looking at these same 9, so this is in-sample: it shows the
label does not hide the real case, not how often it is right elsewhere. Repeat: `node eval/measure-likely.ts`.

## Limits that apply to all

- Two open-source projects, Kafka and Flink (Java and Scala), plus the sample repository and, for Bitbucket only, two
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
