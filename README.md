# ai-workflow-skills

A curated, open-source collection of reusable skills for AI-powered development workflows. Each skill is a structured prompt that can be dropped into tools like [Claude Code](https://docs.anthropic.com/en/docs/claude-code) to automate complex, multi-step tasks with consistent quality.

## Why this exists

AI coding assistants are powerful, but they work best with clear, structured instructions. Writing a great PRD, reviewing architecture, or running a quality audit shouldn't require re-explaining your process every time. Skills solve this by encoding proven workflows into reusable, shareable prompts.

## How skills work

Each skill is a single `SKILL.md` file containing:

- **Frontmatter** (`name`, `description`) — metadata that tells your AI tool when and how to invoke the skill.
- **Body** — a structured prompt that guides the AI through a multi-step workflow (interviews, decision trees, document generation, etc).

```
skills/
  prd/
    SKILL.md        # PRD writing skill
  <skill-name>/
    SKILL.md        # Another skill
```

Every skill lives in its own folder, named after its purpose.

## Available skills

| Skill | Folder | Description |
|-------|--------|-------------|
| **Write a PRD** | [`prd/`](./prd/) | Create production-grade Product Requirements Documents through structured quality gate interviews, decision-tree resolution, and standardized document generation. |
| **Plan Implementation** | [`plan-implementation/`](./plan-implementation/) | Plan a feature implementation with senior staff engineer rigor before writing any code. Covers service ownership, data flow, failure modes, security, and migration strategy. |

## Getting started

### Using with Claude Code

1. Clone or download this repo.
2. Copy the desired skill folder into your project's `.claude/skills/` directory (or wherever your tool reads skills from).
3. Invoke the skill by name or trigger phrase — for example, "write a PRD" or `/write-a-prd`.

### Using standalone

Each `SKILL.md` is self-contained. You can copy-paste the contents directly into any AI assistant's prompt or system instructions.

## Adding a new skill

1. Create a new folder named after the skill's purpose (e.g., `code-review/`, `architecture-decision/`).
2. Add a `SKILL.md` file with the following structure:

```markdown
---
name: your-skill-name
description: A clear description of what this skill does and when to use it.
---

# Skill Title

[Structured prompt content here...]
```

3. Update the **Available skills** table in this README.
4. Submit a pull request.

### Guidelines for writing skills

- **Be opinionated.** A skill should encode a specific methodology, not a generic template.
- **Interview, don't template.** The best skills guide the AI to ask the right questions rather than dump a blank form.
- **Use phases and gates.** Break complex workflows into clear phases with explicit "don't proceed until X" checkpoints.
- **Always recommend.** When presenting decisions, provide a recommendation with rationale — let the user override, not start from zero.
- **Keep it portable.** Skills should be tool-agnostic where possible. Avoid hardcoding paths, tool-specific syntax, or assumptions about the user's stack.

## Contributing

Contributions are welcome. If you have a workflow you find yourself repeating across projects, it's probably a good candidate for a skill. Open an issue to discuss, or submit a PR directly.

## License

MIT
