# claude-skills

Personal [Claude Code](https://claude.com/claude-code) skills.

A skill is a folder with a `SKILL.md` whose frontmatter `description` tells Claude when to load it. Claude reads the descriptions at startup and pulls the full instructions in only when a task matches — so skills cost almost nothing until they're used.

## Skills

### Documents & writing

| Skill | What it does |
|---|---|
| [`customer-facing-spec`](customer-facing-spec) | Write an external product/partner spec that describes behavior and integration requirements while excluding proprietary internals. Includes a mandatory pre-publish leak-check pass. |
| [`markdown-to-formal-doc`](markdown-to-formal-doc) | Turn a rough or AI-drafted Markdown file into a polished formal document, then export it Word/PDF-ready. Covers structural reshaping and removing AI tells. |
| [`md-to-docx`](md-to-docx) | Convert Markdown to a clean `.docx` or PDF where `#`, `*`, `-`, and tables render as real headings, bold, bullets, and tables — not literal symbols. |
| [`writing-clearly-and-concisely`](writing-clearly-and-concisely) | Strunk's rules applied to docs, commit messages, error messages, and UI text. Loads one section at a time to stay cheap. |
| [`runbook`](runbook) | Generate or update an operational runbook under `docs/runbook/`, sized to the project. |

### Workflow

| Skill | What it does |
|---|---|
| [`dispatch`](dispatch) | Hand a prompt to a background subagent and get control back immediately. Supports context-inheriting forks, worktree isolation, and model overrides. |
| [`plan-to-project-tree`](plan-to-project-tree) | Expand one plan or design doc into a `specs/` tree: the doc as central SPEC, a ROADMAP, an `MNN-<capability>` directory per milestone with its milestone SPEC, and numbered feature plans in build order. |
| [`review-plan`](review-plan) | Harden a plan or design doc in a loop: a fresh reviewer subagent finds gaps and ambiguities, the good suggestions get applied, repeat until it approves. |
| [`features-roadmap`](features-roadmap) | Deep-dive a repo with parallel explore agents and write a `FEATURES.md` roadmap covering features, hygiene, build, docs, and security. |
| [`explain-step-by-step`](explain-step-by-step) | Explain code one line or idea per turn, pausing until you say you're ready for the next part. |

## Install

Clone into your user skills directory:

```sh
git clone https://github.com/richyuh/claude-skills.git ~/.claude/skills
```

Already have skills there? Clone elsewhere and copy the folders you want:

```sh
git clone https://github.com/richyuh/claude-skills.git /tmp/claude-skills
cp -r /tmp/claude-skills/dispatch ~/.claude/skills/
```

For a single project instead of your whole account, copy into `.claude/skills/` in the repo.

Run `/help` in Claude Code to confirm a skill loaded, or just describe the task — matching skills fire on their own.

## License

MIT
