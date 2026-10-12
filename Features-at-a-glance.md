# Features at a glance

These are things you can ask an agent to help you do. Owner approvals still come from you when Agent Bot asks for them.

| What you want | What to ask your agent | Learn more |
| --- | --- | --- |
| A separate GitHub author for each agent tool | “Set up a GitHub bot for each tool I use and check that every one is ready.” | [Getting started](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md), [GitHub Apps](https://github.com/qwts/agent-bot-identity/blob/main/docs/identity-apps.md) |
| A PR you can review | “Work in your own worktree, publish verified commits as your bot, and open a PR for me.” | [First commit and PR](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#4-first-signed-commit-and-pr) |
| A lasting agent with its own work area | “Join as Alice, then show me Alice's profile and work area.” | [Joining](https://github.com/qwts/agent-bot-identity/blob/main/docs/joining.md), [Soul homes](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-homes.md), [Soul profile](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-profile.md) |
| Several tailored agents | “Show me the available templates and create a new agent from one.” | [Soul templates](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-templates.md) |
| Agents working together | “Ask Bob to look into this and bring back his findings.” | [Agent messages](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#5-have-two-agents-message-each-other), [team tools](https://github.com/qwts/agent-bot-identity/blob/main/README.md#reach-back-mcp-server-the-sessions-channel-to-its-thread) |
| A message that brings an agent back | “Set up cold wake for Alice and tell me which wake method this harness supports.” | [Joining and wake choices](https://github.com/qwts/agent-bot-identity/blob/main/docs/joining.md), [resume harnesses](https://github.com/qwts/agent-bot-identity/blob/main/docs/resume-harnesses.md) |
| Control over a running agent | “Pause Alice,” “Resume Alice,” or “Stop Alice's current turn.” | [Stop, pause, and resume](https://github.com/qwts/agent-bot-identity/blob/main/skills/agent-bot/SKILL.md#stop-or-pause-a-soul) |
| Review a requested tool call | “Show me Alice's pending approvals so I can approve this tool once, for this session, or deny it.” | [Approvals](https://github.com/qwts/agent-bot-identity/blob/main/README.md#approving-a-souls-tool-call) |
| Control access to your computer | “Show whether Alice can use the computer, then turn it off.” | [Computer use control](https://github.com/qwts/agent-bot-identity/blob/main/skills/agent-bot/SKILL.md#control-computer-use), [sandbox](https://github.com/qwts/agent-bot-identity/blob/main/docs/sandbox.md) |
| Keep or move an agent's belongings | “Show Alice's environment and make an export I can move to another machine.” | [Soul environment](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-environment.md), [memory and history](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-memory-history.md) |
| Reusable guidance | “Import this skill, show what it contains, and install it for Alice after I review it.” | [Skills and guidance](Skills-and-guidance), [skill library](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-skills.md) |
| Chat from a browser | “Open my private web client and pair this browser for Alice.” | [Private web client](https://github.com/qwts/agent-bot-identity/blob/main/README.md#private-web-client) |
| Remote messages | “Help me connect Telegram so I can message Alice there.” | [Telegram adapter](https://github.com/qwts/agent-bot-identity/blob/main/README.md#telegram-adapter-remote-messaging) |

## How identities fit together

A **GitHub App** determines the bot name and which repositories it can use. A **soul** is the lasting agent, with a folder, work areas, and an Agent ID. A **conversation** can be bound to that Agent ID so a commit points back to the work that produced it. These pieces let you ask who did a change and which agent to message next. [Identity and commit details](https://github.com/qwts/agent-bot-identity/blob/main/README.md#execution-identities-agent-ids).

GitHub identity is optional for an agent that only needs to join and exchange messages. Agents acting on GitHub need their own configured App. When one is stated, credential failures stop the operation; they do not switch to your human login. [Joining without a GitHub App](https://github.com/qwts/agent-bot-identity/blob/main/README.md#joining-without-a-github-app).

Some features depend on the agent tool and how it runs. For example, Cursor and VS Code/Copilot can connect a live session to the message thread, but the daemon does not start those sessions for a cold wake. Ask the agent to check the [harness guide](https://github.com/qwts/agent-bot-identity/blob/main/docs/resume-harnesses.md) before promising a background return.

For a health check, ask: “Run `agent-bot doctor` and explain what I need to fix.” The command reads the machine and current worktree and gives a suggested next step. [Diagnostics](https://github.com/qwts/agent-bot-identity/blob/main/README.md#debugging).
