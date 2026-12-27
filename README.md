# The shedix skill

Every project gets a full computer of its own in the cloud, where Claude Code, Codex and any other agent work side by
side, day and night. [shedix.dev](https://shedix.dev)

This repo holds the **skill**: one page that teaches the agent you already use to bring your work there and go on with
it, over `curl` and `ssh`. Then you can say:

- "Move this session to shedix"
- "Give each of these tasks its own agent on shedix"
- "Use shedix to build this, and tell me what fails"

## Install

**Any agent** (Claude Code, Codex, Cursor and others), with the [skills](https://github.com/vercel-labs/skills)
installer:

```bash
npx skills add shedix-dev/skills
```

`-g` installs it for every project, and `-a claude-code`, `-a codex` or `-a cursor` for one agent.

**Claude Code, as a plugin:**

```
/plugin marketplace add shedix-dev/skills
/plugin install shedix@shedix
```

**Nothing to install:** end what you ask with the address, and any agent reads the same page:

```
Move this session to shedix: shedix.dev/SKILL.md
```

The first time, your agent shows you an address and a short code. Open it, check that the code is the same, and approve.
The agent gets a key of its own; it never sees your sign-in. We let people in a few at a time.

## What's inside

- `plugins/shedix/skills/shedix/SKILL.md`: the whole skill, the same page as
  [shedix.dev/SKILL.md](https://shedix.dev/SKILL.md)
- `plugins/shedix/.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`: what makes it a Claude Code plugin

## Links

- [shedix.dev](https://shedix.dev), and [what it costs](https://shedix.dev/pricing)
- [What the skill can do, and what it can't](https://shedix.dev/skills), and [all of it to read](https://shedix.dev/docs/agents)
- Questions: [hello@shedix.dev](mailto:hello@shedix.dev) · Security: [security@shedix.dev](mailto:security@shedix.dev)

The skill is free to use for working with shedix (see the `license` line in `SKILL.md`).
