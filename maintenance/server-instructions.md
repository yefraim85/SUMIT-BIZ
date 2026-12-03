# Announcing skill updates from the MCP server

The skill only suggests an update when the SUMIT MCP server tells it a newer version exists.
Add this line to the server's MCP `instructions` (sent at initialize; Claude Code keeps the first
4,096 characters, so put it near the top):

```
Latest SUMIT skill version: <VERSION>. Users can update from https://github.com/yefraim85/SUMIT-BIZ
```

`<VERSION>` is the `Skill version:` line in `skills/sumit/SKILL.md` on `main`. Either update it
on each server deploy, or have the server read it at startup (and cache it) from:

```
https://raw.githubusercontent.com/yefraim85/SUMIT-BIZ/main/skills/sumit/SKILL.md
```

Parse the line matching `^Skill version: (\S+)$`. If the fetch fails, omit the line - never
announce a version you could not read.
