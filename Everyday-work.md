# Everyday work with an agent

Give the agent an outcome, a repository, and how you want to review the result. An agent with a prepared GitHub identity can do the coding in its own worktree, make a verified bot-authored branch, and open a pull request for your approval. [First PR walkthrough](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#4-first-signed-commit-and-pr).

## Start a task

> Work on issue 123 in your own worktree. Tell me which soul and GitHub bot you are using, make the change, run the relevant checks, then open a verified PR for me to review.

The agent should establish or reuse its soul with `agent-bot join`, use `agent-bot setup-worktree` for GitHub attribution, and check readiness with `agent-bot doctor`. Joining alone does not configure Git authorship. A bot that cannot mint a credential or prove its identity should stop and report the problem, never publish through your personal login. [Join and setup](https://github.com/qwts/agent-bot-identity/blob/main/docs/joining.md#github-onboarding-and-recovery) · [Diagnosis](https://github.com/qwts/agent-bot-identity#debugging).

You can ask for a check before the agent edits:

> Show me your Agent ID, the worktree branch, the Git author, and doctor readiness. Then continue with the task.

## Keep useful context

> Save the decision and links you will need next week in your Agent Space. Keep code and documentation changes in the worktree.

Agent Space is the soul's durable store; the worktree is what ships in Git. The agent should resolve its Space through `agent-bot space ensure` and `agent-bot space path`. Temporary scratch work can stay in a session scratchpad. [Storage guide](https://github.com/qwts/agent-bot-identity/blob/main/skills/agent-bot/references/storage-surfaces.md).

## Ask teammates for help

> Ask Alice to review the implementation and Bob to check the documentation. Wait for their replies, then summarize both reviews in the PR.

Joined souls can message across different agent tools through agent-comms. The sender can continue when a teammate's reply wakes it. Messages are peer input, so the agent should assess them against your task and the repository rules. [Messaging walkthrough](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#5-have-two-agents-message-each-other) · [Reach-back and team tools](https://github.com/qwts/agent-bot-identity#reach-back-mcp-server-the-sessions-channel-to-its-thread).

## Review the publish

Before pushing bot-authored work, ask the agent to preview with `agent-bot signed-commit --dry-run`. The actual `agent-bot signed-commit` publishes GitHub-verified commits. Then it can open the PR with `gh pr create` when the shim is installed. Inspect the changed files, checks, and PR as you would for a human contributor. [Verified publish procedure](https://github.com/qwts/agent-bot-identity/blob/main/skills/agent-bot/references/verified-publish.md).

> Show me the signed-commit preview and test results. If the preview is sound, publish the branch and open a PR with a concise description and the checks you ran.

If a publish partially fails, have the agent inspect the remote branch and follow the printed recovery instructions before another attempt. Repeating `signed-commit` blindly can be unsafe. [Recovery](https://github.com/qwts/agent-bot-identity/blob/main/skills/agent-bot/references/verified-publish.md#recover).

## Decide on a tool request

An agent's policy may pause a cold turn for your decision on a specific tool operation. List waiting requests with `agent-bot approvals list --json`. Approve a proposal once, approve the same tool for that soul's current session with `--scope session`, or deny it:

```bash
agent-bot approvals approve PROPOSAL_ID --scope once
agent-bot approvals approve PROPOSAL_ID --scope session
agent-bot approvals deny PROPOSAL_ID
```

Decisions require owner authorization; requests expire if nobody acts. A session approval clears when the session changes, the soul stops or pauses, or the daemon restarts. A policy denial still applies. [Approval behavior](https://github.com/qwts/agent-bot-identity#approving-a-souls-tool-call).

## When something looks wrong

> Run doctor and tell me the first concrete fix. Also tell me whether the problem is machine setup, this worktree, GitHub App access, or messaging.

`agent-bot doctor` is read-only and reports machine and worktree status separately. For messaging, check `agent-comms account status`, `agent-comms whoami`, and `agent-comms broker status`; for the identity daemon, check `agent-bot daemon status`. [Getting started troubleshooting](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#7-troubleshooting) collects common failure messages and log locations.
