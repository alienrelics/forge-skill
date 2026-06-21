# Forge

A self-contained [Claude Code](https://docs.claude.com/en/docs/claude-code) skill for planning a new build properly — before any code gets written.

Type `/forge`, describe what you want to build in plain words, and it runs a full design-to-plan pipeline: it asks you questions one at a time, stress-tests the idea while it's still cheap to change, writes the project down as a clear spec, walks you through the technical choices in plain language (warning you about anything expensive to undo), recommends tools that would help, then writes a step-by-step build plan with a cost-check gate. **It will not write any code until you've approved both the design and the plan.**

No plugins or add-ons required — everything is in one file.

## The pipeline

```
ask questions → grill the design → fix it → write spec → tech decisions + tooling → write plan → cost-check → hand off
```

Four rules run the whole time:

- **Plain language** — every choice explained by what it does, not how it works.
- **Same 100% picture** — won't leave the design phase until you and it share the identical complete picture.
- **Tooling radar** — flags useful tools/connectors the moment they're relevant, plus a recap.
- **Never guess** — if it's unsure or there are two readings, it asks instead of assuming.

## Install

1. Find your Claude Code skills folder:
   - Windows: `C:\Users\<your-name>\.claude\skills\`
   - macOS / Linux: `~/.claude/skills/`
2. Create a folder named `forge` inside it.
3. Put `SKILL.md` from this repo into that folder.

Final path: `.../.claude/skills/forge/SKILL.md`

## Use

Open Claude Code and type:

```
/forge
```

Then describe what you want to build. Forge takes it from there.

## License

MIT
