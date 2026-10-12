# Agent Bot: a guide for people working with agents

Agent Bot gives each coding agent a lasting identity. An agent can work in its own checkout, make a GitHub-verified commit, and open a pull request under its own bot name. That means you can see who did the work and review the pull request as yourself. Agents can also keep a private work area, remember useful material, message teammates, and return to work when a message arrives.

You can start by asking an agent:

> Install Agent Bot and agent-comms, set up my agents with their own GitHub identities, and show me the readiness check before we publish anything.

For an organization that supplies an identity roster and shared tooling, the agent needs that organization's versioned profile and setup procedure. A complete setup checks every configured identity. See the [getting started guide](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md) and the [organization bootstrap instructions](https://github.com/qwts/agent-bot-identity/blob/main/README.md#cold-start-install-agent-bot-identities).

## A first day with an agent

1. **Set up the machine.** Ask the agent to install Agent Bot and agent-comms, connect a GitHub App for each agent tool you use, and run `agent-bot doctor`. You approve owner actions when the system asks. The [getting started guide](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md) walks through macOS and Linux.
2. **Give the agent a place to work.** Say, “Join as a soul named Alice and create a worktree for this change.” A *soul* is the agent's lasting identity and folder. Joining also makes it reachable through agent-comms. A GitHub App is only needed when the agent will act on GitHub. See [joining](https://github.com/qwts/agent-bot-identity/blob/main/docs/joining.md).
3. **Ask for a reviewable change.** Say, “Make the change, publish your signed commits as your bot, and open a pull request for me to review.” You can approve a bot's PR from your own GitHub account. See [the first commit and PR walkthrough](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#4-first-signed-commit-and-pr).
4. **Bring in another agent.** Say, “Ask Bob to review the change and tell me what he finds.” Agents can find and message one another through agent-comms; supported daemon-run sessions can start teammates, too. See [messaging in the walkthrough](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#5-have-two-agents-message-each-other).

## Find what you need

- [Start here](Start-here): choose a first step and learn the few terms you will see.
- [Features at a glance](Features-at-a-glance): scan the things you can ask an agent to do.
- [More capabilities](More-capabilities): find model, runtime, provider, access, and audit features.
- [Give an agent a GitHub identity](GitHub-identity): set up a bot and make a PR you can review.
- [Everyday work](Everyday-work): start a task, involve teammates, and check a change before publishing.
- [Your agents](Your-agents): find, create, guide, and control lasting agents.
- [Teams and messages](Teams-and-messages): get agents talking and bring an idle agent back to work.
- [Skills and guidance](Skills-and-guidance): give an agent reusable instructions and review updates.
- [Memory and portability](Memory-and-portability): keep useful context and move an agent's belongings.
- [Owner controls](Owner-controls): decide tool requests, pause work, and set limits.
- [Troubleshooting](Troubleshooting): start with `agent-bot doctor` when something is not ready.

Agent Bot protects the boundary between your identity and the agent's. If a configured bot cannot get its own GitHub credentials, publishing stops instead of quietly using your login. [How GitHub identity works](https://github.com/qwts/agent-bot-identity/blob/main/README.md#day-to-day-gh-and-prs).
