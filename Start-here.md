# Start here

Agent Bot gives a coding agent a durable identity and, when you enable the GitHub identity feature, its own GitHub bot. That lets you see who did the work and approve an agent's pull request from your human account. An agent's identity is called a **soul**: it has a name, an Agent ID, a folder for its instructions and memory, and a place for its work. One soul can keep its identity across conversations. [Read the overview](https://github.com/qwts/agent-bot-identity#agent-bot-identity).

The GitHub bot is optional. Agents can join [agent-comms](https://github.com/qwts/agent-comms), talk to teammates, and keep their own work areas without a GitHub App. To commit and publish as a bot, you enable the GitHub identity feature and set up the agent's worktree. Joining by itself does **not** change the Git author or GitHub credentials. [See how joining works](https://github.com/qwts/agent-bot-identity/blob/main/docs/joining.md).

## Choose a starting point

| You want to… | Go to… |
| --- | --- |
| Give coding agents GitHub bot identities and review their PRs | [GitHub identity](GitHub-identity) |
| Create, find, direct, or retire a durable agent | [Your agents](Your-agents) |
| Ask an agent to make a change and publish a verified PR | [Everyday work](Everyday-work) |
| Diagnose an install or an agent that cannot act | [Troubleshooting](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#7-troubleshooting) |

For a first hands-on run, the repository's [Getting started guide](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md) walks through installation, a GitHub App, an agent's first PR, and two agents messaging each other.

## What to ask your agent

You can start with ordinary requests. Give the agent a clear outcome, then let it use the installed Agent Bot commands and its own skill instructions:

> Check which soul and GitHub identity this session is using. Tell me whether this worktree is ready to make a bot-authored PR.

> Join as a new soul named Alice, make a worktree for this issue, and open a verified pull request for review.

> Show me the souls available on this machine and which are running or paused.

> Diagnose why this agent cannot push. Show me the first action I need to take; do not switch to my personal GitHub login.

The exact setup depends on your machine and organization. Ask the agent to run `agent-bot --version`, use that release's `--help`, and run `agent-bot doctor` before changing a broken installation. The installed [Agent Bot skill](https://github.com/qwts/agent-bot-identity/blob/main/skills/agent-bot/SKILL.md) gives agents the supported workflow. [Doctor's report](https://github.com/qwts/agent-bot-identity#debugging) checks the machine and current worktree separately.

## Three places an agent puts things

Worktrees hold code and files that belong in a Git commit or pull request. The scratchpad is temporary work for one session. Agent Space holds the soul's durable notes and other belongings between conversations. Ask the agent to use `agent-bot space ensure` and `agent-bot space path` to find its space; a guessed folder path can point to the wrong soul. [See the storage guide](https://github.com/qwts/agent-bot-identity/blob/main/skills/agent-bot/references/storage-surfaces.md).

## The owner stays in control

An agent may ask you to approve a sensitive tool call or a change to its own definition. You can pause it, stop its current turn, control computer use, and inspect its environment and history. The owner authorization step may use Touch ID, a Mac password, or another configured proof. A soul cannot approve its own owner actions. Start with [Your agents](Your-agents) for those controls. [See owner controls](https://github.com/qwts/agent-bot-identity/blob/main/skills/agent-bot/SKILL.md#approve-a-tool-call).
