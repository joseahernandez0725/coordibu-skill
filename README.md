# CoordiBu skill

An agent skill for [CoordiBu for Jira](https://github.com/joseahernandez0725/coordibu-demo), a Forge app built for
Codegeist 2026. Done should mean done: when the code behind a Done work item changes later, CoordiBu shows which of its
lines changed and which commit changed them. [`SKILL.md`](SKILL.md) tells an agent to ask CoordiBu, before it changes a
file, which Done work wrote lines that are still in it, whether open work clashes with its own on the same lines, and
to read and leave hand-overs.

## Install

1. A site admin turns on CoordiBu's MCP tools: admin.atlassian.com → the site → Connected apps → CoordiBu → Details →
   Tools → "Expose tools to MCP-compatible apps".
2. Add the MCP server to your agent. For the Codegeist judges' app it is
   `https://mcp.atlassian.com/forge/a224ffd4-e3be-4eb5-a0c9-18e4a083aea2` (sign-in with OAuth). In Claude Code:
   `claude mcp add --transport http coordibu https://mcp.atlassian.com/forge/a224ffd4-e3be-4eb5-a0c9-18e4a083aea2`
3. Copy `SKILL.md` to `.claude/skills/coordibu/SKILL.md` in your project, or to `~/.claude/skills/coordibu/SKILL.md`
   for all projects.

## The tools

| Tool | What it answers |
|---|---|
| `work-item-code-check` | Whether a Done work item's lines changed, by which commit |
| `stale-work-items` | Every Done work item in a project whose lines changed |
| `done-work-on-file` | Which Done work wrote the lines still in a file, before an agent changes it |
| `open-work-clashes` | Which open work changes the same lines, and which Done work it changes |
| `read-handovers` | The hand-overs left on a work item |
| `leave-handover` | Leaves a hand-over; the only tool that writes, and it never changes the work item |

Every answer has `ok`: when it is false the tool refused or could not answer, and nothing was written.

## Evidence

[`evidence/SUMMARY.md`](evidence/SUMMARY.md) lists each figure CoordiBu's claims rest on (for example, 9 of 46 Kafka
issues flagged by line against 35 by file), measured with the same core the app runs, with its date and its limits;
[`evidence/results/`](evidence/results/) has every run and [`evidence/review/`](evidence/review/) the
line-by-line reviews. The scripts and paths they name (`eval/`, `core/`, `app/`,
`docs/stages/`) are in CoordiBu's source repository, which is private; read access is available to the judges on
request.

## License

This repository (`SKILL.md`, this README and `evidence/`) is under the [Apache License 2.0](LICENSE).
Copyright 2026 Jose Alejandro Hernandez. The CoordiBu app itself is not part of it.
