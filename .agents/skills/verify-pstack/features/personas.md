# Personas

Two markdown subagent personas ship in `agents/`: `poteto-agent.md` (a delegate during a poteto-mode run) and `comment-sicko.md` (read-only comment reviewer). The parent chat runs the playbook. Harnesses with persona support install them into their persona directory; others inline the persona after any worker kickoff line.

## Sub-features

- `persona-files`: both files exist with `name` and `description` frontmatter.
- `persona-links`: the README and skill links to `agents/*.md` resolve.
- `persona-install`: where installed (pi: `~/.pi/agent/agents/`), the copy matches the checkout byte for byte.

## How to get to it (user POV)

- On cursor, spawn `subagent_type: "poteto-agent"` from a parent agent.
- On other harnesses, use the `harness` skill's persona operation. Harnesses with custom persona support use a persona directory, such as `~/.pi/agent/agents/` on pi; otherwise the brief includes the persona text.

## Driving it with pi

Preconditions:

- doctor has run this session (the checker's `agents/*.md` frontmatter audit is the source-side bulk check).

- Frontmatter and link audit, expect `check: ok` (it covers `agents/*.md`): `python3 .agents/skills/verify-pstack/verify.py check`
- Install drift check. If `~/.pi/agent/agents/poteto-agent.md` exists, expect no output: `diff ~/.pi/agent/agents/poteto-agent.md agents/poteto-agent.md` (same for `comment-sicko.md`).
- Check per file. If an installed copy exists, diff it against the checkout. If a persona file is absent from the persona directory (the directory itself can exist without the files), record `verified-unreachable: <persona> not installed`. To prove the inline route, spawn a fresh subagent with that persona file's full text in its brief and capture evidence that it received the persona. A cold load of a different skill does not prove this route.

## Gotchas

- An installed persona copied long ago drifts silently from the checkout. diff, never assume.
- Do not install or overwrite a persona from a verification run. That mutates the user's harness config, and repair belongs to a setup action.
- The inline route means persona absence does not break poteto-mode. Treat a missing install as a finding, not a failure of the skill.
