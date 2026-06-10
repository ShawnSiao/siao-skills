# siao-skills Repository Rules

## Repository Shape

- Put distributable skills under `skills/siao-*`.
- Each skill must be self-contained: `SKILL.md`, optional `agents/openai.yaml`, and optional `references/`, `scripts/`, or `assets/`.
- Do not link from a skill to files outside its own skill directory. Root `docs/` is for maintainers and README support only.
- Keep `SKILL.md` concise. Move long templates, source policies, galleries, and examples into `references/`.

## Naming

- Skill folder names use lowercase ASCII, digits, and hyphens.
- Public skills use the `siao-` prefix for discoverability.
- Frontmatter contains only `name` and `description`.

## Quality

- Validate each changed skill with the official quick validator before claiming completion.
- Include concrete examples in README, not just capability lists.
- When adding a skill, update `.claude-plugin/marketplace.json`, the root README skill table, and any language mirrors.

## Safety

- Skills that analyze real people, public events, allegations, private relationships, crime, sex, minors, medical status, or legal disputes must default to source-labeled, non-defamatory, privacy-preserving language.
- Do not write skills that help doxxing, harassment, impersonation, or unverified accusations.
