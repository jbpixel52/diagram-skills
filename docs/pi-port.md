# Pi coding agent port

This repository is a fork of
[Paldom/diagram-skills](https://github.com/Paldom/diagram-skills) ported to the
[Pi coding agent](https://pi.dev). The skills, scripts, themes and design system
are the upstream work (MIT); the changes below make them load, resolve and run
inside Pi without a Claude Code harness.

## Install

```bash
pi install git:github.com/jbpixel52/diagram-skills
```

Or from a local checkout:

```bash
pi install ./diagram-skills
```

Pi reads `package.json` → `pi.skills` and loads every `skills/<name>/SKILL.md`.
The package declares only skills (no extensions). Remove it with
`pi remove git:github.com/jbpixel52/diagram-skills`. Pi checks a git package for
updates on startup or `/reload`; bump `package.json` `version` when cutting a
fork release.

The Agent Skills CLI also works and puts the skills in `~/.agents/skills/`,
which Pi discovers:

```bash
npx skills add jbpixel52/diagram-skills -a pi -y
```

Note that `skills.sh` runs external Snyk/Socket audits and currently reports a
critical finding for `mermaid-draw` (upstream), which blocks that CLI install
unless `--bypass-audit` is passed. `pi install` does not run that external audit;
review the scripts yourself before installing if that matters to you.

## What changed for Pi

| Area | Upstream (Claude Code) | Pi port |
| --- | --- | --- |
| Distribution | `.claude-plugin/` manifests, `npx skills add` | adds root `package.json` with `"pi": {"skills": ["./skills"]}`; `.claude-plugin/` kept for upstream compatibility |
| Slash invocation | `/illustrate <idea>`, `/diagram-review` | Pi skills are commands `/skill:<name>`; docs, evals and handoffs use `/skill:illustrate`, `/skill:diagram-review`, … |
| Arguments | `$ARGUMENTS` substituted by Claude Code | no substitution: Pi appends the text after `/skill:name` to the skill block as the user message; `illustrate` reads that text and asks if it is empty |
| Bundled paths | `${CLAUDE_SKILL_DIR}` expanded by Claude Code | `<skill-dir>` placeholder: each SKILL.md tells the model to substitute the absolute parent directory of its own `location` (Pi reports it as `References are relative to …`); no undefined env vars in commands |
| Subagents / forking | `context: fork` + `agent: general-purpose` in `illustrate`; `spawn_drawer.py --agent claude` | Claude-only frontmatter removed (`context`, `agent`, `argument-hint`); `illustrate` runs inline in the current Pi session; `spawn_drawer.py` defaults to `--agent pi` using `pi --print --no-session` with tools, extensions, skills, prompt templates and context files disabled in an empty temp directory; `claude`/`codex` remain available through `acpx` |
| Second-opinion review | `acpx ... codex exec` | `diagram-review/references/checklist.md` documents the read-only `pi --print --tools read --model <other>` path first, with `acpx` as an alternative |
| Headless pipeline | `acpx ... claude exec -f ask.md` | `pi --print --no-session --no-context-files "$(cat ask.md)"` (documented in `illustrate`); `acpx` kept for other harnesses |
| Developer hooks | `.claude/hooks/` + `.claude/settings.json` | kept for upstream contributors; Pi does not read `.claude/` hooks. Run `make check` manually or via git hooks |

### Frontmatter supported by Pi

Pi reads `name`, `description`, `license`, `compatibility`, `metadata`,
`disable-model-invocation` (and ignores `allowed-tools`). `illustrate` keeps
`disable-model-invocation: true` so it is invoked only as
`/skill:illustrate`. The Claude-specific `argument-hint`, `context: fork` and
`agent:` keys were removed from all distributed skills.

### Skill directory layout

Pi package installs keep all seven skills as siblings under the package's
`skills/` directory, so sibling references such as
`<skill-dir>/../diagram-review/scripts/svg_lint.py` resolve. `npx skills add`
also installs all seven as siblings under `~/.agents/skills/`. If you copy only
one skill by hand, copy `diagram-review` too (or install the whole package) so
the lint/render sibling scripts exist.

## Verify a change

```bash
make check
```

Then load the package with Pi's own skill loader and confirm 7 skills with no
diagnostics (run from the repository root):

```bash
node --input-type=module -e '
import { loadSkills } from "/path/to/@earendil-works/pi-coding-agent/dist/core/skills.js";
const r = loadSkills({ cwd: process.cwd(), skillPaths: ["./skills"], includeDefaults: false });
console.log(r.skills.map(s => s.name));
console.log(r.diagnostics);
'
```

Or install it and check `/reload` / `/skill:illustrate` in an interactive Pi
session. `pi list` shows the configured package.

## Syncing with upstream

```bash
git fetch upstream
git rebase upstream/main
```

After a sync, re-apply the Pi-specific edits listed above if upstream touched
the same lines: `<skill-dir>` path placeholder, the frontmatter cleanup, the
`/skill:` references, `spawn_drawer.py --agent pi`, and the `package.json`
manifest. Keep `CHANGELOG.md`'s upstream entries intact; add port notes under
`[Unreleased]`.
