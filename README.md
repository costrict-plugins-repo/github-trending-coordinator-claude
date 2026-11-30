# coordinator-claude has moved to agent-coordinator

**This repository is archived. Development continues at
[dbc-oduffy/agent-coordinator](https://github.com/dbc-oduffy/agent-coordinator).**

`agent-coordinator` is the successor: the same engineering operating model, with install guides for
Claude Code, Codex, Grok, agy and Muse Code. Its version numbers restart at 0.1.0, so 0.1.0 there is
newer than 4.6.38 here.

## Where to go

| You want to | Go to |
|---|---|
| Install | [agent-coordinator / INSTALL.md](https://github.com/dbc-oduffy/agent-coordinator/blob/main/INSTALL.md) |
| See what changed | [agent-coordinator / CHANGELOG.md](https://github.com/dbc-oduffy/agent-coordinator/blob/main/CHANGELOG.md) |
| Report a problem | [agent-coordinator / issues](https://github.com/dbc-oduffy/agent-coordinator/issues) |
| Get the engine it runs on | [agent-klabauter](https://github.com/dbc-oduffy/agent-klabauter) (was `claude-klabauter`) |

## If you installed from here

The plugin is now `coordinator@agent-coordinator`. In Claude Code:

```
claude plugin marketplace add dbc-oduffy/agent-coordinator
claude plugin install coordinator@agent-coordinator
```

Then remove the old entry, if `claude plugin list` still shows one. The
[install guide](https://github.com/dbc-oduffy/agent-coordinator/blob/main/INSTALL.md) covers the
other hosts and the engine.

## This repository

Nothing here is updated any more. The code, tags and licence stay as they were. The previous README is
[in the history](https://github.com/dbc-oduffy/coordinator-claude/blob/20f7288fb5e43532a443a930df91bbd4b94764c0/README.md).
