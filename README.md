# skills

My agent skills.

| Skill | What it does |
| --- | --- |
| [decisions](skills/decisions/SKILL.md) | Lists the taste and design decisions an agent made that the prompt didn't cover, with the options it passed over. |

## Install

```sh
bunx skills add gempir/skills -g
```

Pull later changes with `bunx skills update -g`.

## Add a skill

Create `skills/<name>/SKILL.md` with `name` and `description` frontmatter, then add a row to the table above.

For a skill that should only run when asked for, set `disable-model-invocation: true` in the frontmatter (Claude Code)
and copy `skills/decisions/agents/openai.yaml` next to it (Codex).
