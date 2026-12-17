# MCP on the judges' app 4.6.0, on the clean site, 2026-12-17

The judges' app (a224ffd4-…) at 4.6.0 on coordibu-judges-test, a site without Rovo. An MCP client of our own
(dynamic client registration, PKCE, OAuth consent given by José) connected to
`https://mcp.atlassian.com/forge/a224ffd4-e3be-4eb5-a0c9-18e4a083aea2` and made these 11 calls. The token stayed in the
client's memory. What each answer said, in short:

| Call | Answer | As it should? |
|---|---|---|
| `open-work-clashes` DEMO-7 | No other open work changes the same lines; `doneWork`: "Merging it changes lines that Done work wrote: DEMO-3"; `doneWorkChanged` line 7 (`Math.round` → `Math.ceil`); `doneWorkNotChecked` empty | yes |
| `open-work-clashes` DEMO-5 | 1 clash (DEMO-6, line 2); DEMO-3 line 2 in `doneWorkChanged`; `doneWorkNotChecked` empty | yes |
| `open-work-clashes` DEMO-1 (Done) | `ok: true`, "DEMO-1 is Done; clashes are checked for open work." | yes |
| `work-item-code-check` DEMO-1 | "2 of the 10 lines of code it wrote were changed later." | yes |
| `work-item-code-check` DEMO-3 | "None of the 8 lines of code it wrote was changed since Done." (the open pull requests are not merged) | yes |
| `work-item-code-check` DEMO-7 (in progress) | "DEMO-7 is not Done; CoordiBu watches Done work." | yes |
| `work-item-code-check` DEMO-999 (does not exist) | `ok: false`, "DEMO-999 cannot be read (Jira answered 404)." | yes |
| `stale-work-items` DEMO | 4 Done work items, 1 stale (DEMO-1) | yes |
| `done-work-on-file` DEMO `src/tax.ts` | DEMO-3, 8 lines still there, 0 changed | yes |
| `done-work-on-file` DEMO `../etc/passwd` | `ok: true`, no Done work item wrote lines there (only kept reads are looked up; no file is read) | yes |
| `read-handovers` DEMO-4 | 1 hand-over (the one left on 2026-12-16) | yes |

Not covered: what a model does with these answers. These are the tools' own answers, called directly.
