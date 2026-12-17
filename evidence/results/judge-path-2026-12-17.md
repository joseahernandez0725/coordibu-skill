# The judge's path on a new Jira site, 2026-12-17

A new free Jira Cloud site (coordibu-judge-path), created for this test with the Kanban template and nothing else.
CoordiBu 4.6.0 installed from the installation link (Jira only), then `docs/testing-instructions.md` followed step by
step.

| Step | What happened |
|---|---|
| 1. Install | The link installs 4.6.0 on Jira. |
| 2. Get started | **Not found where the text said.** "Apps" in the sidebar lists only "Explore more apps"; Jira's settings menu has no CoordiBu entry, and "Manage apps" moved to admin.atlassian.com, whose app page has no link to it. The page opens from its address. Fixed in the text: the address. |
| 2. Sample project | Created in about 20 seconds; the page then says what each work item will show. |
| 3. DEMO-1 | 2 of 10 lines changed by `da1a9abf85`, lines 2–3 before and after. The commit was found through the commit message: a new site has no GitHub connection in Jira. **Still true** recorded. |
| 4. DEMO-2, DEMO-4 | Only reformatted (4 lines not counted); rename followed. |
| 5. DEMO-5, 6, 7 | Clash on line 2 between PR #1 and PR #2, both change DEMO-3's line 2; DEMO-7 no clash, changes DEMO-3's line 7. |
| 6. Project page | **Hidden under "More (9)"** among the project's tabs; after Still true it says "Nothing to decide", which a judge could read as broken. Fixed in the text. |
| 7. Bitbucket | Connected `bitbucket:coordibu/coordibu-demo`: all 4 Done items read again in about a minute, the decision kept, DEMO-7's answer the same with a bitbucket.org link. Disconnect went back to GitHub. |
| 8. MCP | The switch is "Enable tools" at the bottom of Details (no "Tools" tab), with a confirmation. Fixed in the text. Then, over OAuth on this site: `work-item-code-check` DEMO-1 → "A person confirmed it is still true on 2026-12-17"; `done-work-on-file` src/tax.ts → DEMO-3, 8 lines; `open-work-clashes` DEMO-7 → DEMO-3, `doneWorkNotChecked` empty; `stale-work-items` → 0 of 4. |

Seen and left as is: the panel shows the Done date in the viewer's time zone ("Done 2026-12-16") and the decision
date in UTC ("on 2026-12-17").

## After STAGE_29M (4.7.0)

Get started is now also a `jira:globalPage` and a plain `jira:adminPage`: it shows in the sidebar's **Apps → CoordiBu**
and in Settings → Marketplace apps → CoordiBu. Checked on the development app first (6.7.0, a minor version: no new
permission), where the global page found the existing DEMO project.
