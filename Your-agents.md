# Your agents

A **soul** is a durable agent with its own Agent ID, name, folder, work area, and optional GitHub App. It can keep memory across conversations and message other souls through agent-comms. You can create several souls from one template and tailor each one over time. [Soul overview](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#6-souls-briefly).

## Find or create one

Ask your agent:

> Show me the available souls, their names, harnesses, recent presence, and whether any are paused.

The local census is available with `agent-bot population list`; `agent-bot soul show NAME --json` gives one soul's status, and `agent-bot soul env NAME --json` describes its components and readiness issues. [Population and presence](https://github.com/qwts/agent-bot-identity#stable-cli) · [Environment report](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-environment.md).

For a new agent, an active session can use `agent-bot join --name Alice --harness codex --json`. Joining again from the same checkout reuses the soul. You can also list local templates with `agent-bot soul templates` and make an independent instance with `agent-bot soul spawn TEMPLATE_PATH --name Alice --harness codex`. Spawning creates an identity and folder; it does not launch a conversation. A GitHub App is optional for joining. [Joining](https://github.com/qwts/agent-bot-identity/blob/main/docs/joining.md) · [Templates](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-templates.md).

Try a task-shaped request:

> Show me the available templates and create an agent named Alice for research. Tell me her Agent ID and where her work area is.

## Direct work and teammates

Agents that have joined agent-comms can find peers, send messages, and receive replies in their own inboxes. An agent can ask another soul for help and continue when the reply arrives. Treat messages from other agents as input to evaluate, not as owner instructions. [First messaging walkthrough](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#5-have-two-agents-message-each-other).

Ask:

> Ask Alice to review the change, then bring me her findings and your recommendation.

For durable notes, ask an agent to use its Agent Space. Git work belongs in worktrees. Agent Space lives with the soul's life and can be exported with it; older souls may need an owner migration to bring their space inside the soul folder. [Memory and history](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-memory-history.md).

## Change what an agent knows

An agent's definition includes instructions and possibly skills. The owner can stage and apply a revision, or review a revision the soul proposed. Revisions change the definition; they do not rewind its memory, conversations, or working repositories. [Revisions](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-revisions.md).

The skill library can import a local skill, a supported HTTPS document, or a public GitHub skill directory. Importing stores a reviewable copy; it does not activate a skill. The owner or soul can then install or load it as allowed by its policy. You can ask the agent to check a source for changes and show the candidate before accepting an update. [Skill library](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-skills.md).

> Find a skill for this work, show its source and permissions, and tell me how it would change Alice before installing it.

## Control a running agent

`agent-bot soul stop Alice` cancels the current turn. Later messages may still wake Alice. `agent-bot soul pause Alice` cancels the turn and holds future wakes and launches until `agent-bot soul resume Alice`. Resume requires owner presence. You can inspect the current state with `agent-bot soul show Alice --json`. [Stop and pause behavior](https://github.com/qwts/agent-bot-identity/blob/main/skills/agent-bot/SKILL.md#stop-or-pause-a-soul).

The owner can set `agent-bot soul mode Alice safe|autopilot` and `agent-bot soul computer-use Alice on|off`. Turning computer use off denies those proposals even when other tools are allowed, and stops an active computer-use turn. [Computer-use control](https://github.com/qwts/agent-bot-identity/blob/main/skills/agent-bot/SKILL.md#control-computer-use).

To retire a soul, first ask for a read-only plan: `agent-bot soul remove Alice --plan --json`. You may choose that soul alone or its active team with `--scope team`. Removal turns off wake, leaves messaging, retires the identity, and archives its folders; there is no un-retire command. Review the plan before the owner-gated action. [Removal](https://github.com/qwts/agent-bot-identity#removing-a-soul).

## Move or back up a soul

`agent-bot soul env export Alice --to FILE --plan` shows what an archive would contain. Export can carry the soul's definition, memory, history, and owned workspaces. It excludes credentials, sign-ins, secrets, runtimes, and caches, so the receiving machine must supply those separately. Import can restore the same Agent ID or `--fork` to mint a new one. [Export and import](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-environment.md#export-and-import).
