# Give an agent a GitHub identity

With GitHub identity enabled, an agent can commit, push, and open a pull request as its own GitHub App bot. You can then review and approve that PR from your human account. Each App can be installed on only the repositories that agent needs. [Why use separate bot identities](https://github.com/qwts/agent-bot-identity#agent-bot-identity).

## First, install the toolkit

On macOS, install from Homebrew. Source and headless Linux instructions are in the [Getting started guide](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#2-install).

```bash
brew tap qwts/agent-bot-identity https://github.com/qwts/agent-bot-identity.git
brew install agent-bot
agent-bot --version
```

If your organization has a governed identity roster, use that roster and procedure. For the `qwts` organization, ask the agent to follow [agent bot organization operations](https://github.com/qwts/qwts-agent-org/blob/main/docs/agent-bot-operations.md) and the repository's [cold-start procedure](https://github.com/qwts/agent-bot-identity#cold-start-install-agent-bot-identities). The request **“install agent bot identities” means every configured App and requested harness tool**, not just the agent currently talking to you. From your account, prepare the machine with `--machine-only`; bind identity from the agent's own account or a checkout that explicitly states the bot. Do not treat your own checkout as the bot because an agent happens to be running in it.

You can tell your agent:

> Install agent bot identities for our organization. Find the versioned organization profile and shared tooling procedure, prepare my account's machine state, then verify the complete configured roster and tell me what remains.

## Create or connect a GitHub App

You do these owner steps for each agent tool that needs to act on GitHub. Enable the add-on, create an App, then install that App on the repositories it may use. Creating the App does not install it. [Detailed first-run instructions](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#3-give-an-agent-its-github-identity).

```bash
agent-bot identity addon github-identity on
agent-bot identity app create --manifest --name you-claude-agent --open
```

Open the printed `installUrl` and choose the allowed repositories. If you already have an App, use `agent-bot identity app connect --id APP_ID --key-file /absolute/path/to/key.pem` instead of creating one. Assign the App to its harness:

```bash
agent-bot identity app assign you-claude-agent --harness claude
```

Repeat for the tools in your roster. An organization profile can supply the full roster and mapping. [Managed App commands](https://github.com/qwts/agent-bot-identity/blob/main/docs/identity-apps.md) cover connection, rotation, and removal.

## Prepare and check the machine

From your own account, run the machine phase without binding your checkout to a bot:

```bash
agent-bot bootstrap --with-gh-shim --machine-only
agent-bot doctor --machine-only --json --require-schema-version 1
```

If you are working from this source checkout before the stable command is installed, use `./agent-bot bootstrap` for the first run. A governed installation may use `--profile /path/to/organization-profile.json` or the organization selected in `~/.config/agent-sop/config.toml`. Doctor reports readiness without making changes; a ready machine still needs an agent worktree before it publishes as that bot. [Cold-start steps](https://github.com/qwts/agent-bot-identity#cold-start-install-agent-bot-identities).

In the agent's own account, or a checkout with a stated App identity, finish the worktree phase and check it:

```bash
agent-bot bootstrap --worktree-only
agent-bot doctor --json --require-schema-version 1
```

## Connect a soul to a worktree

Have the agent join as a soul, record the returned Agent ID for its session, and create or prepare a worktree **inside that soul's work area**. The normal first-run sequence is in [Getting started](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#join-the-agent-and-make-a-worktree). `agent-bot join` gives the agent its durable identity and links a checkout; `agent-bot setup-worktree` separately writes the Git bot author, credential helper, and hooks. An MCP-capable agent can also bind its conversation to that worktree. [Joining and recovery](https://github.com/qwts/agent-bot-identity/blob/main/docs/joining.md#github-onboarding-and-recovery).

Ask your agent:

> Join as Alice using this harness. Make a worktree for the requested change in Alice's work area, bind this conversation if MCP is available, run setup-worktree, and show me the identity checks before editing.

## Publish for review

Once the agent has made and tested its changes, it can preview the signed publish, publish the branch as the App, and open the PR:

```bash
agent-bot signed-commit --dry-run
agent-bot signed-commit
gh pr create --base main --head BRANCH --title "Change title" --body "What changed and how it was checked"
```

The preview makes no network calls. With the installed `gh` shim, the bot gets a short-lived token automatically. A token or identity failure stops the bot operation; it must not fall back to your GitHub login. For a partial publish or a failed verification, follow the command's recovery guidance and inspect the remote branch before trying again. [First PR walkthrough](https://github.com/qwts/agent-bot-identity/blob/main/docs/getting-started.md#4-first-signed-commit-and-pr) · [Verified publishing](https://github.com/qwts/agent-bot-identity/blob/main/skills/agent-bot/references/verified-publish.md).
