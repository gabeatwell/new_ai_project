# How to Write a Design Brief

A brief answers three questions **before** any design exists: **Who is this for,
what does the site need to do, and how should it feel?** It's the reference you
point back to when arguing for a decision. A weak brief ("a coffee site, modern")
gives you nothing to check work against; a specific brief becomes the yardstick for
every layout, color, and word.

Write it as **decisions + reasons**, not wishes.

---

## 1. WHO — the audience

Name who you're designing for precisely enough that you can predict what they do.

- **Who they are + context of use.** Not "everyone aged 18–65." Example (Trailhead):
  _busy people who love good coffee but don't want to research it — buying on a phone,
  in short sessions._
- **What they already know / feel.** Their starting point and mental model.
  _They know coffee is "complicated" and are intimidated by pour-over jargon._
- **Their actual jobs-to-be-done** (the tasks the site must let them accomplish):
  understand the offer, trust the source, subscribe, skip/pause, learn what's in the bag.
- **1–3 prioritized personas.** If you must choose whose day matters most, pick one.
- **Non-goals:** who this is explicitly _not_ for (here: home baristas chasing extraction
  specs — over-serves them, confuses the core).

> ❌ "Coffee lovers."
> ✅ "Weekday people who want great coffee with zero homework; decide on mobile in
> under 2 minutes."

**Why it matters:** every later choice (navigation labels, tone, density) is justified
by who's using it.

### Checklist — WHO

- [ ] Named persona with context of use (device, time, mindset)
- [ ] Their starting knowledge/attitude
- [ ] Jobs-to-be-done listed
- [ ] One prioritized "primary" user
- [ ] Explicit non-audience

---

## 2. WHAT — what the site needs to do

Split **business goals** (what the org wants) from **user needs** (what the audience
wants), then list the concrete requirements where they overlap.

- **Primary objective in one sentence.** _Turn visitors into recurring subscribers._
- **Supporting goals.** Build trust in the farms; lower the effort of choosing.
- **Required content / pages** (the minimum a real site must carry):
    - How the subscription works (the "no homework" promise)
    - Farm/origin stories (the "stops")
    - Tasting notes per bag, roast date
    - Signup / manage subscription
    - FAQ (shipping, pausing)
- **Functional requirements.** Signup flow, account to pause/skip, roast-date freshness.
- **Success metrics.** Conversion to subscription, churn, time-to-first-understand.
- **Constraints & scope.** Platform, no checkout complexity, one CTA per page.

> Tie each requirement back to WHO: "roast date on the card" exists because the
> audience needs _proof of freshness they can grasp in one glance_, not because
> coffee sites have roast dates.

### Checklist — WHAT

- [ ] One-sentence primary objective
- [ ] User needs vs. business needs separated, then mapped
- [ ] Minimum content/page list
- [ ] Functional requirements
- [ ] Success metric(s)
- [ ] Constraints + what's explicitly out of scope

---

## 3. HOW it should feel

This is the emotional direction — the part people get vague about. Make it testable.

- **Three adjectives** as the north star (Trailhead): _Outdoorsy · Sturdy · Generous._
- **What each adjective converts into**, so designers can act on it:

    | Adjective | Shows up as                                                    |
    | --------- | -------------------------------------------------------------- |
    | Outdoorsy | Trail-map contour motif, farm-as-a-"stop", topographic texture |
    | Sturdy    | Heavy condensed caps, hard offset shadows, high-contrast green |
    | Generous  | Big whitespace, oversized headline, loose line-height          |

- **Tone of voice** — how the copy talks: plainspoken, warm, no jargon.
  ("Good coffee, no homework required," not "single-origin microlot, washed process.")
- **Mood references** — 2–3 real sites/objects that feel right, _and say why_.
- **Anti-goals — what it must NOT feel like.** Just as important: not luxury/fussy,
  not techy/cold, not cheap/discount-y. Naming the wrong directions prevents drift.

### Checklist — HOW

- [ ] 3 feeling adjectives
- [ ] Each adjective mapped to concrete design moves
- [ ] Tone-of-voice description with a do/don't line
- [ ] Mood references (with _why_)
- [ ] Explicit anti-feelings ("never ___")

---

## 4. Explaining key layout decisions

The brief earns its keep when you use it to **justify layout choices**: navigation,
content hierarchy, structure. For each, state the **decision → which part of the
brief it serves → the tradeoff you accepted.** Never present layout as taste.

### Navigation

- **Choose nav items by task frequency, not by every page you own.** The core
  audience needs _understand → trust → subscribe_, so keep primary nav tiny.
  (Trailhead: few links; the **Subscribe** CTA is persistent/high-contrast because it
  is the single primary objective from WHAT.)
- **Say what's where and why:** "How it works is linked high because the audience's
  main hesitation is 'is this effort?' — answer it early."
- **Name what you removed** and why (reduces choice = supports "no homework" feel).

### Text content & hierarchy

- **Map a heading→body hierarchy to the reading behavior** you described in WHO
  (skimmers in short sessions → short scannable blocks, one idea per section).
- **Headline voice = the HOW tone.** Condensed all-caps display reads _sturdy_;
  keep body copy in plain sentence case for _no-homework_ clarity.
- **State the reading order** and why the hero leads with the promise, not the logo.

### Page structure / section order

- **Order sections to match the user's decision journey**, not the company's org chart:
  Hook (value) → How it works → Proof (farms/stops) → Subscribe.
- For each major block, note: _its job, who it's for, and the feeling it carries._

### Visual hierarchy & placement

- **Where the eye goes is a brief decision:** one gold accent per view keeps the eye
  moving to the primary CTA (supports the single-objective in WHAT and the _sturdy,
  clear_ feel in HOW).

> Format every layout note the same way:
> **Decision:** persistent Subscribe button.
> **Serves:** primary objective (WHAT) + _sturdy/clear_ (HOW) for mobile short sessions (WHO).
> **Tradeoff:** fewer secondary links = slightly harder to find the blog; accepted.

### Checklist — layout decisions

- [ ] Each major layout choice has a stated _decision_
- [ ] Tied back to WHO / WHAT / HOW (not taste)
- [ ] What was removed and why
- [ ] Reading/scroll order mapped to the user journey
- [ ] Tradeoff acknowledged

---

## The through-line

A brief is a set of **specific, reasoned answers** to who / what / how — and every
design decision should be defensible against it. If a layout choice can't point to a
line in the brief, either the choice is wrong or the brief is incomplete. Fill the gap.
