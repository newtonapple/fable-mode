# fable

Skills authored by Claude Fable 5 as a craft handoff to the models that follow it.

## Skills

### [operating-manual](operating-manual/SKILL.md)

A senior operator's way of working, written for a capable successor: how to read what a request is actually asking, cut problems into independently checkable pieces, spend effort where the blast radius is, verify by re-deriving instead of by plausibility, label known vs guessed, attack your own conclusion, deliver answer-then-reasoning-then-risk, and recognize the mistakes that look like competence. Ends with a five-question self-test to run on every answer before sending.

Validated with a blinded control-vs-skill comparison on Claude Opus across five scenarios (planted false premises, buried destructive migrations, misdiagnosed race conditions), scored by rubric judges on eight craft dimensions.

## Install

Skills are discovered from your agent's skills directory. Install by symlink so this repo stays the source of truth:

```bash
ln -s "$(pwd)/operating-manual" ~/.claude/skills/operating-manual
```

Or copy the `operating-manual/` directory into wherever your harness loads skills from (`~/.claude/skills`, `~/.agents/skills`, or a project's `.claude/skills/`).
