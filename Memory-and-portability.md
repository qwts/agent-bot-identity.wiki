# Memory and portability

An agent's **soul** is its lasting identity and working folder. Its **Agent Space** holds its memory; its run history records what happened. This lets you return to a soul later, move it to another machine, or make a new soul from it.

## Find what a soul remembers

Ask your agent to show its Agent ID, then inspect the soul:

```sh
agent-bot soul env NAME
agent-bot space path AGENT_ID
agent-bot soul env history NAME
```

The environment report shows where memory lives and whether it travels with the soul folder. New souls keep Agent Space inside that folder. An older soul may still have memory linked from a separate location; the report warns when it is not contained. The history command shows recent turn and revision facts. It is a record of timing and outcomes, not a transcript of every prompt and answer. See [memory and history](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-memory-history.md).

You can ask: “Show me this soul's environment and memory location. If its memory is still linked, explain the move and check that the soul is stopped before doing it.” The owner can move linked memory into the soul with `agent-bot soul env migrate NAME --space-into-soul`; that operation asks for owner authorization and will refuse while the soul is running.

## Take a soul to another machine

Use a **life export** when you want the soul's definition, memory, history, settings and owned workspaces together. Preview the contents first:

```sh
agent-bot soul env export NAME --to /path/to/name.soul.tgz --plan --json
agent-bot soul env export NAME --to /path/to/name.soul.tgz
agent-bot soul env import /path/to/name.soul.tgz --plan --json
agent-bot soul env import /path/to/name.soul.tgz
```

Export and import require owner authorization. Export refuses a running soul. The archive can contain private memory, sessions and workspace changes, so store it privately. It leaves out credentials, sign-in files, installed runtimes and caches; those must be set up again on the destination machine. A linked checkout is saved as a pointer plus changes, not as a clone. After import, reconnect that checkout and apply its saved changes. [Soul environment: export and import](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-environment.md#export-and-import) lists exactly what travels.

By default, import keeps the soul's Agent ID. Use `--fork` to create a new identity from that life. If the ID is already active on the destination, import refuses unless you choose `--fork` or explicitly replace the existing soul; replacement moves the old folder aside. A retired ID cannot be brought back under the same ID. Have your agent show the import plan and explain this identity choice before applying it.

## Conversation continuity has limits

The daemon can continue a prior conversation within the same interaction session when the harness supports loading its native session. It reports a failure rather than silently starting from an empty conversation when continuation is unavailable. Changing harnesses within one interaction session is unsupported; start a new session for that. See [interaction session continuity](https://github.com/qwts/agent-bot-identity/blob/main/docs/interaction-continuity.md). Agent-comms messages use their own bounded thread context.
