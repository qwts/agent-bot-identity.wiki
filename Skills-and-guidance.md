# Skills and guidance

A skill is a set of reusable instructions an agent can draw on for a kind of work. Agent Bot keeps imported skills in a library and can place a reviewed skill in a soul's own folder. You can also ask the agent to load an installed skill into one supported worktree when it is useful, then unload it afterward. [Skill library guide](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-skills.md).

Try asking:

> Import this skill from its local folder or public URL. Show me what was captured and any links it could not follow. Then install it for Alice after review.

Importing does not activate the skill. Agent Bot can import a local skill directory, an HTTPS `SKILL.md` document, or a public GitHub skill directory. It records where the material came from and keeps a separate editable copy. [Import and source limits](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-skills.md#https-documents-and-instruction-dependencies).

## Keep a skill useful

- **Check the source:** “Check this imported skill for changes and show me the candidate.” The accepted copy stays in place while you review differences. [Compare without adopting](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-skills.md#compare-without-adopting).
- **Apply a reviewed update:** “Show the proposed update and any local edits it would affect, then apply the reviewed version.” [Review and apply an update](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-skills.md#review-and-apply-a-source-update).
- **Teach the soul a useful piece:** “Show what Alice could learn from this skill before changing Alice's instructions.” Learning uses the soul's revision process, so a proposal or owner decision controls what becomes part of its lasting definition. [Learning through a revision](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-skills.md#learn-useful-pieces-through-a-soul-revision).
- **Use it for one workspace:** “Load this installed skill into Alice's worktree for this task, then unload it.” Workspace loading supports specific harness folders and keeps that temporary copy out of commits. [Workspace loading](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-skills.md#load-into-a-workspace).
- **Inspect what Alice has:** “Show Alice's installed skills and whether they have changed since installation.” [Skill status](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-skills.md#status).

Search is available when the host has a search adapter configured. The current `local-text` adapter searches eligible text in the soul's live instructions and skills and cites matching file lines. An unconfigured host reports that search is unavailable. [Search](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-skills.md#search).

## Scheduled skill maintenance

You can ask Agent Bot to schedule a soul's maintenance turn or run one now:

> Show Alice's skill maintenance status. If it is ready, schedule it every 24 hours and show me the run history.

Scheduling takes an owner decision. Importing or installing a skill does not create a schedule, and a schedule does not grant the agent new tool permissions. The daemon records each run's outcome. Current maintenance reports limited coverage; notices are available for a host to read but are not automatically delivered. Review the result before treating it as a finished knowledge update. [Dream maintenance guide](https://github.com/qwts/agent-bot-identity/blob/main/docs/soul-skill-dream-design.md).

Agent Bot can also point an agent to its installed operating instructions with `agent-bot skill agent-bot --for <subcommand>`. For organization process documents, `agent-bot sop` lists and shows the selected reference pack. [Runtime skill](https://github.com/qwts/agent-bot-identity/blob/main/skills/agent-bot/SKILL.md), [SOP references](https://github.com/qwts/agent-bot-identity/blob/main/README.md#sop-reference-documents).
