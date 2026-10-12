# Owner controls

You decide what an agent may do, when it may run, and which actions need your approval. Ask your agent to show its proposed action and the relevant soul's name or Agent ID before changing a control.

## Pause, stop, and wake

```sh
agent-bot soul show NAME
agent-bot soul pause NAME
agent-bot soul stop NAME
agent-bot soul resume NAME
agent-bot soul cold-wake AGENT_ID show
```

Pausing or stopping a soul can clear temporary tool approvals. Cold wake determines whether a new message starts an idle soul; changing it requires owner authorization. The [CLI reference](https://github.com/qwts/agent-bot-identity/blob/main/README.md#stable-cli) lists the available controls, and [joining](https://github.com/qwts/agent-bot-identity/blob/main/docs/joining.md#what-it-does) explains wake choices.

## Decide a waiting tool request

When a soul's policy asks for approval during a daemon turn, inspect the waiting request and decide it yourself:

```sh
agent-bot approvals list --json
agent-bot approvals approve PROPOSAL_ID --scope once
agent-bot approvals deny PROPOSAL_ID
```

The request identifies the soul, tool, short summary and expiry. `once` is the default; `--scope session` allows the exact tool for that soul across turns in the same harness session. The daemon still asks for your presence before accepting either decision. A denied or expired request stays denied. Session approvals clear when the session changes, the soul stops or pauses, or the daemon restarts. A policy denial still wins. See [approving a tool call](https://github.com/qwts/agent-bot-identity/blob/main/README.md#approving-a-souls-tool-call).

## See and limit where an agent writes

Souls start in `warn` mode for **write confinement**: recognized editor tools report writes outside the soul's work area, but allow them. The owner can inspect a report and choose `deny` for stricter handling:

```sh
agent-bot soul confinement-report AGENT_ID
agent-bot soul confinement AGENT_ID deny
```

Changing the mode requires owner authorization. This is a guardrail on supported file tools, not an operating system sandbox; shell commands and other tools are not fully covered. Keep the agent's OS permissions and harness sandbox appropriate for the work. [Write confinement](https://github.com/qwts/agent-bot-identity/blob/main/docs/confinement.md) gives its coverage and limits.

The agent gets short-lived GitHub tokens through the daemon. Its GitHub App keys and other credentials stay in protected stores. If a stated bot identity cannot obtain a token, GitHub operations fail rather than use your personal login. [Soul credentials](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-credentials.md) explains the stores.

## Grant one action as yourself

If you set up [delegation grants](https://github.com/qwts/agent-bot-identity/blob/main/docs/delegation-grants.md), a soul can request one named GitHub action as your human account: comment on an issue or PR, close or reopen one, or request review. You approve that exact action at the owner prompt, and the daemon performs it once. The soul never receives your token. Approving or merging a PR cannot be delegated this way.

For durable decisions on an issue or PR, an [owner-signed statement](https://github.com/qwts/agent-bot-identity/blob/main/docs/owner-statements.md) can carry your words and scope. Verification counts as owner approval only when the local key service vouches for the pinned keys. A signed statement does not bypass a runtime owner prompt or grant a credential.
