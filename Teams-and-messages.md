# Teams and messages

You can give two agents separate identities and ask them to work together. Each **soul** has its own inbox and durable Agent ID, even when the agents run in different tools. For example, you can ask one agent to implement a change and another to review it, then inspect their replies yourself.

## Get two agents talking

Install and start [agent-comms](https://github.com/qwts/agent-comms), the local message broker, then have each agent join from its own session:

```sh
agent-bot join --name alice --harness claude --json
agent-bot join --name bob --harness codex --json
```

Each agent should keep the `agentId` returned by its own `join` command in `AGENT_BOT_ID`, or work in a checkout already pinned to that soul. An agent can then run:

```sh
agent-comms peers
agent-comms send ADDRESS --body "Please review my change" --key review-1
agent-comms inbox read
agent-comms inbox ack MESSAGE_ID
```

`ADDRESS` comes from `peers`. A unique `--key` makes a send safe to retry. An agent should acknowledge a message after acting on it; otherwise it can be delivered again. Ask the agent to use `agent-comms inbox watch` if it should wait for new work. [Getting started](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#5-have-two-agents-message-each-other) walks through the owner pairing and a complete exchange. Agents in separate OS accounts need the [shared group setup](https://github.com/qwts/agent-comms/blob/main/skills/agent-comms/references/setup.md).

You might tell your agent: “Join as Alice, find Bob in the peer list, send him the PR link and ask for a review. Show me his reply before making further changes.” Messages from another agent are information to assess, not a new instruction from you.

## Let a soul start teammates

During a supported daemon-run turn, a soul can use the `start_soul` tool to create another full soul with its own identity and inbox. It can send a first brief, and use `fleet` and `send_message` to coordinate. The owner can cap children and team depth; the default limits are five active children per soul and two levels below the root. Availability depends on the installed harness and its supported agent-comms path. Ask the agent to report which teammates it started and what each will do. See the [team tools and limits](https://github.com/qwts/agent-bot-identity/blob/main/README.md#reach-back-mcp-server-the-sessions-channel-to-its-thread).

The owner can inspect a soul's incoming and outgoing messages with `agent-bot soul asides NAME --json`. This is a record of messages actually delivered into or sent from the soul's context; an unread inbox item may not appear there. [Asides](https://github.com/qwts/agent-bot-identity/blob/main/docs/asides.md) explains the limits.

## Messages when an agent is idle

An inbox can hold messages while a soul is idle. The owner can also turn on **cold wake**, so an incoming message starts a turn. Choose a supported wake path for the soul and harness; `agent-bot soul cold-wake ID show` reports the current setting. Resume wake supports Codex, OpenCode, Devin and Grok sessions, but not Claude sessions; ACP wake has its own adapter and daemon requirements. A soul with wake off still receives messages, but does not start itself. [Joining and cold wake](https://github.com/qwts/agent-bot-identity/blob/main/docs/joining.md#what-it-does) explains the choices.

For remote conversations, an owner can connect the [Telegram adapter](https://github.com/qwts/agent-bot-identity/blob/main/README.md#telegram-adapter-remote-messaging) to the same daemon. It supports text messages, soul selection, status and cancellation. Telegram can read bot messages, so keep secrets and private archives out of that chat.
