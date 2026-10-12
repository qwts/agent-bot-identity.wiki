# More ways to use Agent Bot

The main guides cover a first setup and daily work. These are other things you can ask an agent to show or help you configure. Some need an owner decision or a supported harness; ask the agent to check its environment before making a promise.

| If you want to… | Ask your agent… | Details |
| --- | --- | --- |
| Change the model used by one soul | “Show Alice's current model and the choices her harness offers. Set the one I choose.” | [Soul model and runtime commands](https://github.com/qwts/agent-bot-identity/blob/main/README.md#stable-cli) |
| Give a soul its own language tools or agent harness | “Show which runtimes Alice needs, what is missing, and the pinned install plan.” | [Soul runtimes](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-runtimes.md) |
| Choose an AI provider and supply its key | “Show Alice's provider requirements and which secrets are missing. Let me supply the value privately.” | [Providers and secrets](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-providers.md) |
| Separate a soul's tool sign-in from yours | “Show whether Alice has her own tool home and what moving her sign-in would involve.” | [Tool homes](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-tool-homes.md) |
| Use trusted team procedures | “Show which SOP documents apply to Alice and whether their exact version has been trusted.” | [SOP reference documents](https://github.com/qwts/agent-bot-identity/blob/main/README.md#sop-reference-documents) |
| See a proposed change to a soul's instructions | “Show Alice's pending revision and the files it would change before I decide.” | [Soul revisions](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-revisions.md) |
| Limit what a soul can write or launch | “Show Alice's write confinement and sandbox status, then explain the available settings.” | [Write confinement](https://github.com/qwts/agent-bot-identity/blob/main/docs/confinement.md), [sandbox](https://github.com/qwts/agent-bot-identity/blob/main/docs/sandbox.md) |
| Review actions after the fact | “Show recent audit receipts for Alice and explain any refusals.” | [Audit and optional metrics](https://github.com/qwts/agent-bot-identity/blob/main/docs/metrics.md) |
| Rotate or remove an agent tool's GitHub App | “Show the Apps assigned to my tools and the effect of rotating this key or removing this App.” | [Managed GitHub Apps](https://github.com/qwts/agent-bot-identity/blob/main/docs/identity-apps.md) |
| Chat away from the terminal | “Open the private web client and help me pair this browser.” | [Private web client](https://github.com/qwts/agent-bot-identity/blob/main/README.md#private-web-client) |
| Send remote text messages | “Show me how to connect the Telegram adapter and which soul I can reach.” | [Telegram adapter](https://github.com/qwts/agent-bot-identity/blob/main/README.md#telegram-adapter-remote-messaging) |
| Move an agent to another machine | “Preview a life export, tell me what it leaves out, and restore it on the new machine after I choose whether to keep its Agent ID.” | [Memory and portability](Memory-and-portability) |

The [full command list](https://github.com/qwts/agent-bot-identity/blob/main/README.md#stable-cli) and `agent-bot --help` cover exact syntax. When the installed release differs from this repository's current source, use that release's help and run `agent-bot doctor` to check readiness.
