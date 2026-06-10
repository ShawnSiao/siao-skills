# Creating Skills In siao-skills

Use this guide when adding a new skill to the repository.

## Checklist

1. Choose a focused user job.
2. Name the skill `siao-<job>` using lowercase ASCII and hyphens.
3. Create `skills/<name>/SKILL.md` with frontmatter containing only `name` and `description`.
4. Keep `SKILL.md` concise and move long templates or examples into `references/`.
5. Add `agents/openai.yaml` with display name, short description, and default prompt.
6. Validate the skill with the official validator.
7. Update `.claude-plugin/marketplace.json`.
8. Update `README.md` and `README.en.md`.

## Skill Structure

```text
skills/siao-example/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── optional-reference.md
```

Add `scripts/` only when repeatable deterministic work is required. Add `assets/` only for templates, images, fonts, or other output resources.

## README Rule

Every public skill needs one realistic prompt and one small output excerpt. The excerpt should make the value obvious without requiring a full tutorial.

## Safety Rule

If a skill may affect real people, money, legal matters, medical matters, privacy, public accusations, or reputation, include explicit cautious-language and source-labeling instructions in `SKILL.md`.
