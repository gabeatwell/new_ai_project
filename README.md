# Design Workspace

A reusable, versioned workspace for doing design work with an AI agent in the loop. Apply
it to **whatever you are currently building**: the structure and rules are general; only
the output changes project to project.

The repo is organized as a small methodology. Each folder teaches one step of the process
and also collects the artifacts you produce for that step. The bundled guide files use a
worked example (a "Trailhead" coffee-subscription study) purely to show the method in
practice. When you run the workspace for real, the brief and notes you write describe your
project, not that example.

The point of the repo is that every visual decision can be traced back to a written reason.
That discipline is what makes it usable both by a human revisiting the project later and by
an agent working alongside you now.

---

## Directory map

The folders split into two kinds of thing: **guides** (the method) and **work** (your
images and notes for the current project). `inspo/` and `layout/` are where you drop
reference images.

| Path                     | Type    | What it holds                                                                           |
| ------------------------ | ------- | --------------------------------------------------------------------------------------- |
| `notes/brief.md`         | guide   | How to write a WHO / WHAT / HOW brief before any design exists.                         |
| `notes/how-to.md`        | guide   | How to take specific design notes and write human-readable HTML/CSS/TS.                 |
| `inspo/`                 | images  | Your general reference images: color, type, illustration, photography, texture, motion. |
| `inspo/gen-inspo.md`     | guide   | How to turn those references into actual design rules.                                  |
| `layout/`                | images  | Layout reference screenshots: navs, heroes, section grids, footers.                     |
| `layout/layout-inspo.md` | guide   | How to read and adapt layout references into your own wireframes.                       |
| `style-tiles/how-to.md`  | guide   | How to build a one-page style tile from concept, palette, type, components.             |
| `style-tiles/demo.png`   | example | A finished tile showing what a completed deliverable looks like.                        |
| `README.md`              | entry   | This orientation and the agent-collaboration guide below.                               |

Right now the image folders (`inspo/`, `layout/`) hold only their how-to guides. Add your
own reference images as you work, and consider keeping at least one example image in each
folder, the way `style-tiles/` carries `demo.png`, so a new collaborator or agent can see
what a good input looks like.

---

## The intended pipeline

The folders imply a deliberate order of work. Each stage produces an artifact you commit
before moving on, so the next stage (and the agent) always has the prior decision on disk.

1. **Brief** `notes/brief.md` -> write your own brief. Lock WHO, WHAT, HOW, and the three
   adjectives. Nothing downstream is valid until this exists.
2. **Gather inspiration** `inspo/` -> drop reference images here; reduce each to a named
   trait and a transferable rule in a notes file.
3. **Layout** `layout/` -> add layout screenshots here; read them region-by-region and
   wireframe your own structure.
4. **Style tile** `style-tiles/` -> assemble palette, type, and components into one tile.
5. **Build** -> implement the approved tile as HTML/CSS/TS following `notes/how-to.md`.

The recurring test from every guide: if a choice cannot point to a line in the brief,
either the choice is wrong or the brief is incomplete. Fill the gap before continuing.

---

## Working with an AI agent in this repo

This is the heart of the workspace. The guides were written so an agent can act on them,
but an agent is only as good as the context you give it. Treat the repo as the agent's
durable memory and follow a few conventions.

### Principle: the repo is the shared context

An agent starts each session without your head. The files in this repo are how it learns
the project. Concretely:

- **Decisions live in files, not chat.** When the agent proposes a palette or layout, the
  moment it is accepted it belongs in a notes file. Chat scrolls away; the repo is the
  source of truth the next session will read.
- **Reference the file, do not re-explain it.** Ask "critique my hero against
  `notes/brief.md`" instead of pasting the brief into every prompt. The agent reads it.
- **Pair every image with a text note.** An agent may not be able to infer the _intent_ of
  a reference from the image alone. Keep each image in `inspo/` or `layout/` matched to a
  short line somewhere (a notes file, or a caption in the folder) naming the trait and the
  rule it produced. The image is the evidence; the note is the argument.
- **Specificity is the contract.** The guides demand exact values (hex, weight, px,
  duration). The same holds for your instructions: a precise ask gets a precise design;
  "make it pop" gets noise.

### Set a project rule file

Create an `AGENTS.md` in the repo root so every agent session auto-loads the same ground
rules. Keep it short and pointed at the methodology. For example:

    # AGENTS.md

    This is a design workspace for the current project.
    The brief in notes/brief.md is the yardstick for every decision.
    Before proposing any visual change, tie it to a WHO/WHAT/HOW line from the brief.
    Never present a layout or color choice as taste; give decision, reason, tradeoff.
    Record accepted decisions in the relevant notes file, not only in chat.
    Reference images go in inspo/ and layout/; keep each paired with a note naming the
    trait and rule it produced.
    Use the conventions in notes/how-to.md for any HTML/CSS/TS you write.

That single file removes most of the repeated instructions you would otherwise type.

### Keep the brief current before you delegate

The brief is load-bearing. If it is thin, the agent fills the silence with generic
defaults, which is exactly what the guides warn against. Before a design task, confirm
your `notes/brief.md` answers:

- the three feeling adjectives;
- the primary objective in one sentence;
- the anti-goals (what the work must never feel like).

The anti-goals matter most for agent work: they let the agent reject its own plausible-but-
off-brief ideas without you catching each one.

### Use the same critique loop

The strongest pattern here is generate-then-audit against the brief:

1. Ask the agent to propose in the repo's vocabulary (a named swatch with hex + role, a
   type pairing with weights, a section-order rationale).
2. Ask it to score each proposal against WHO / WHAT / HOW and flag anything that fails.
3. Accept, edit, or reject; then have it write the accepted result into the right file.

This turns the agent into a fast junior designer that explains its reasoning, rather than
a black box that returns a pretty picture you cannot defend.

### Example prompts by stage

These are phrased for this repo's files and left project-agnostic. Use them as starting
points and swap in your own project's specifics.

- **Brief:** "Interview me to complete `notes/brief.md` for the project I am working on.
  Push back on any vague answer and convert every adjective into a concrete, testable rule."
- **Inspiration:** "Review the images in `inspo/`. For each, name the trait, abstract it
  into a transferable rule, and say which of my brief's adjectives it serves. Flag the ones
  that serve none."
- **Layout:** "Read the screenshots in `layout/` using `layout/layout-inspo.md`. Propose a
  section order for my page that matches my audience's decision journey, and justify each
  block against the brief."
- **Style tile:** "Following `style-tiles/how-to.md`, draft a palette of about five named
  swatches (name, hex, role) and a two-to-three-font system with weights and case, for the
  adjectives in my brief."
- **Build:** "Implement this approved tile as HTML/CSS using `@layer` and tokens per
  `notes/how-to.md`. No magic values; pull every color and size into a variable."
- **Audit:** "Compare my current style tile to `notes/brief.md` and list every decision that
  cannot cite a line in the brief. These are the ones to fix or cut."

### What the agent should do versus what you decide

Leave the agent to gather, abstract, draft, quantify, and check consistency. Keep the
judgment calls to yourself: which adjective wins in a conflict, what to cut, whether a
borrowed pattern actually fits your audience. The guides put it well: the reference supplies
the argument, you supply the judgment. The agent is a very fast way to assemble arguments;
it should not silently make the ones that define the work.

---

## Git workflow for this workspace

If you just initialized the repo, a lightweight, milestone-based history makes the project
navigable for both you and future agent sessions, because `git log` becomes a record of when
each decision was made.

### One-time setup

    git branch -M main
    git remote add origin <your-repo-url>
    git push -u origin main

### Commit at decision milestones, not at every save

Good moments to commit: the brief is locked; a new reference image is added with its rule;
a layout is approved; a style tile is finalized; a build compiles. Each commit is a
defensible state.

### Write messages that reference the brief

Because the whole repo is about traceable decisions, commit messages should name the
decision and what it serves. For example:

    Lock brief and define palette

    Set primary, ground, one accent, and text color with hex + role.
    Serves the single primary objective (WHAT) and the chosen feel (HOW).

This keeps history useful as documentation and gives an agent real context when it inspects
past changes.

### Suggested `.gitignore`

Add this so the repo stays focused on design artifacts:

    node_modules/
    dist/
    .DS_Store
    Thumbs.db
    *.log

---

## House rules that keep it easy to use

- Drop reference images in `inspo/` and `layout/`, and keep at least one example image per
  folder (like `style-tiles/demo.png`) so inputs and outputs both have a model to follow.
- Pair every image with a one-line note naming the trait and rule it produced; an image on
  its own carries no rationale.
- Update the notes file the moment a decision changes; stale docs mislead an agent worse
  than no docs.
- Keep one direction per style tile, and name files after their angle (for example
  `style-tiles/<concept>-<angle>.png`).
- When in doubt, ask "which line of the brief does this serve?" If there is no answer, fix
  the work or the brief.

## The through-line

This repo works as an AI-assisted design space because it encodes reasons, not just results.
It is not tied to any one product: point it at whatever you are designing now. Keep the brief
specific, keep decisions and reference images on disk, and direct the agent at both. Done that
way, the workspace stays coherent whether the next pair of eyes is yours, a teammate's, or an
agent's.
