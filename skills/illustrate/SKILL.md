---
name: illustrate
description: Draws a minimalist technical illustration end to end from one idea - brief, format choice, draw, one review - in the current Pi session. Invoked explicitly as /skill:illustrate <idea>.
license: MIT
disable-model-invocation: true
---

# illustrate

The one entry point: `/skill:illustrate <idea>`. Runs the three engines in order
and reports. It holds no rules of its own — the brief, the drawing constraints,
and the checklist live in `diagram-brief`, `mermaid-draw` / `illustration-draw`,
and `diagram-review`. Pi appends the text after `/skill:illustrate` to this
skill block as the user message, so that text must carry everything: the idea,
the destination if known, the personal take, and any file paths. If there is no
text after the command, ask for the idea instead of guessing. If a skill is
missing here, install the Pi package first:
`pi install git:github.com/jbpixel52/diagram-skills`.

To run another skill in this pipeline, load its `SKILL.md` from its
`<location>` in the available-skills list and follow it; `/skill:` commands are
for the user, not for nesting inside this run.

## Steps

1. **Brief.** Run `diagram-brief` on the user's text after this command block.
   If the input is only a title, let it declare assumptions rather than stall.
   It writes
   `diagram-design/<slug>/brief.md`; pass that path explicitly to the next
   step — never let a draw skill pick up an older brief by default.
2. **Draw.** Run the routed skill — `mermaid-draw` for Markdown destinations,
   `illustration-draw` for feeds, articles, slides — with the brief path. That
   skill owns the whole mutation budget (three repairs, regenerations included)
   and the review (one pass, plus at most one re-check after a FIX or REDRAW,
   always followed by a fresh lint and render). Do not review again here.
   Pass the design system along (`--design-system` path from the brief, else
   whatever `$DIAGRAM_DESIGN_SYSTEM` / `./design-system.md` resolve to). If the
   route is a handoff (`/design`, FigJam, drawio-skill, archify, diagram-design),
   output the brief and the design-system path with the handoff instruction
   from the router and stop.
3. **Animate** only when the brief's Motion line or the user's text asks for a
   GIF, video, or animation: run `diagram-animate` on the reviewed SVG
   (`pipeline` for a wide left-to-right diagram, else `reveal`) and look at its
   frames. Ask before its one-time `--allow-install`.
4. **Report** in one block: the takeaway and assumptions, the artifact paths
   (source, SVG, PNGs, GIF/MP4 if animated), the design system used, the review verdict with residual findings, and what was
   left out. Never commit or push.

## Headless from another harness

The same pipeline runs headless through `pi --print`. Write the ask to a file
and pass it as the prompt — never splice user text into unquoted shell code.
Run it in a throwaway directory: Pi's print mode runs model-chosen tools
without permission prompts, so give it a directory where writes cannot hurt.

```bash
mkdir -p /tmp/illustrate && cd /tmp/illustrate
printf '%s\n' '/skill:illustrate <idea, destination, take>' > ask.md
pi --print --no-session --no-context-files "$(cat ask.md)"
```

What leaves the machine: the ask, the files the session reads in that
directory, and whatever the provider receives (its session metadata; project
context if you run it inside a repo, which is why the directory is empty).
For Claude Code or Codex sessions, the upstream `acpx` path still works:
`acpx --approve-all --timeout 1200 claude exec -f ask.md`.

## Gotchas

- There is no `$ARGUMENTS` substitution in Pi: the user's text follows this
  skill block. Anything said earlier in the conversation is not assumed unless
  it is written in the idea or the brief.
- One controller per request: this skill orchestrates; the draw skill mutates
  and reviews within its budget; nothing here re-opens the loop.
- A handoff is a valid outcome, not a failure — say so plainly.
