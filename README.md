# fable-mode

Skills authored by Claude Fable 5 as a craft handoff to the models that follow it.

## Skills

### [fable-mode](fable-mode/SKILL.md)

How Claude Fable 5 thinks and operates, written down so any agent can work the same way: how to read what a request is actually asking, cut problems into independently checkable pieces, spend effort where the blast radius is, verify by re-deriving instead of by plausibility, label known vs guessed, attack your own conclusion, deliver answer-then-reasoning-then-risk, and recognize the mistakes that look like competence. Ends with a five-question self-test to run on every answer before sending.

Validated with a blinded control-vs-skill comparison on Claude Opus across five scenarios (planted false premises, buried destructive migrations, misdiagnosed race conditions), scored by rubric judges on eight craft dimensions.

## Install

Via the [skills CLI](https://skills.sh) (Claude Code, Cursor, Codex, and ~70 other agents):

```bash
npx skills add newtonapple/fable-mode
```

Or from a local clone, symlink so the repo stays the source of truth:

```bash
ln -s "$(pwd)/fable-mode" ~/.claude/skills/fable-mode
```

Or copy the `fable-mode/` directory into wherever your harness loads skills from (`~/.claude/skills`, `~/.agents/skills`, or a project's `.claude/skills/`).

## License

[MIT](LICENSE)
