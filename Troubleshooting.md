# Troubleshooting

When something fails, ask the agent to show the exact error and run the read-only diagnosis first:

```sh
agent-bot doctor
agent-bot doctor --machine-only
agent-bot doctor --json --require-schema-version 1
```

The human output gives one next action for the first problem it finds. The JSON report keeps separate, secret-free results for the machine, configured GitHub Apps and current worktree. `--machine-only` is useful before any agent checkout exists. [Getting started: troubleshooting](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#7-troubleshooting) has the full first-pass checklist.

| What you see | What to check |
| --- | --- |
| Commit or PR shows your name, or the wrong bot | In the agent's worktree, check `git config user.name` and the soul binding. Rejoin the intended soul and run `agent-bot setup-worktree` there. Also check for an unintended `GH_AGENT_APP` or `agentBot.app` override. |
| GitHub token or `gh` is refused | Check `doctor` for the App key, installation and live token mint. A stated bot identity does not fall back to your human login. Make sure the App is installed on the target repository. |
| `worktree-binding-unusable` | The soul-bound session lacks a usable live binding. Join as that soul or rebind its worktree with `agent-bot setup-worktree`; rerun `doctor`. |
| Message says `unbound` or `broker-unreachable` | Run `agent-comms account status`, `agent-comms whoami`, `agent-comms broker status`, and `agent-bot daemon status`. Use the soul's pinned worktree or its Agent ID, and start or repair the broker if needed. |
| An idle soul received a message but did not reply | Check `agent-bot soul cold-wake AGENT_ID show`. With wake off, the message stays in the inbox. A chosen wake path also needs its supported harness and daemon binding. |
| An export, import or memory move refuses | Run `agent-bot soul env NAME` and the operation's `--plan --json` where offered. Stop the soul before a migration or export. For import, inspect whether the Agent ID already exists and choose keep, fork or replace deliberately. |

For bot identity failures, [README failure modes](https://github.com/qwts/agent-bot-identity/blob/main/README.md#failure-modes) explains common App errors. For messaging, use the [agent-comms setup and recovery guide](https://github.com/qwts/agent-comms/blob/main/skills/agent-comms/references/setup.md).

## Logs and platform limits

On macOS, the agent-bot daemon log is `~/Library/Logs/agent-bot/daemon.log`; the agent-comms broker logs are under `~/Library/Logs/agent-comms/`. On headless Linux, use `journalctl --user -u agent-bot-daemon.service` and `journalctl --user -u agent-comms-broker.service`. `agent-bot audit tail` shows audit receipts on either platform. Treat logs and exported reports as private when sharing them.

The [headless Linux bundle](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#headless-linux) installs both tools and user services. [Windows support](https://github.com/qwts/agent-bot-identity/blob/main/docs/windows.md) covers specific daemon, credential and local messaging pieces; a complete packaged and live end-to-end Windows setup has not yet been established. Check that guide before relying on a macOS or Linux instruction on Windows.
