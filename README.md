# Design like a platform

A design system process for people who aren't designers: treat the design system
like a platform, not a coat of paint. It has a spec, one source of truth, a
contract test, shared components and iterative design notes. Every screen is a
client.

**Read it:** https://florassss.github.io/design-like-a-platform/

## What's here

- [`design-system-for-non-designers/SKILL.md`](design-system-for-non-designers/SKILL.md):
  the process as a skill any coding agent can follow.
- `index.html`: the write-up page (built with the system it describes).

## Use the skill with Claude Code

```bash
mkdir -p ~/.claude/skills/design-system-for-non-designers
```

```bash
curl -fsSL https://raw.githubusercontent.com/Florassss/design-like-a-platform/main/design-system-for-non-designers/SKILL.md -o ~/.claude/skills/design-system-for-non-designers/SKILL.md
```

Then ask your agent to design, restyle or clean up a screen. The skill is picked
up automatically.

## The eight steps

1. Describe what it does, then 3 references for the vibe.
2. Write a spec that replaces every default.
3. Ship 5 core components first.
4. Keep one source of truth, with a test that fails on drift.
5. Spec, build, screenshot.
6. Run the default detector until it comes back empty.
7. Count instead of feeling.
8. Keep iterative design notes.

Made while building Talkie, a voice assistant for the Mac.
