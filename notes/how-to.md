# How to Write Design Notes (and Human-Readable Code)

Two linked skills: capturing design decisions **specifically**, and writing the
HTML/CSS/TS that implements them so a human can read it later. Vague notes rot;
specific notes become a system.

---

## Part A — Taking notes on design details (be specific)

The rule: a note is only useful if someone could rebuild the decision from it
alone. Write **exact values + the reason**, never adjectives alone.

### 1. One note = one decision, in a repeatable shape

For every detail, record:

- **What** — the concrete value (hex, font + weight, px, duration…).
- **Why** — the reason it exists / which brand quality it serves.
- **Rule** — how to reuse it ("X is always Y"), not just describe it.

> ❌ "Use a warm accent for energy."
> ✅ "Alpenglow `#D29224` = the only accent fill. Appears _only_ in pills, the
> button offset-shadow, and one highlight per paragraph. Rule: one gold element
> per view, or it stops reading as an accent."

### 2. Quantify instead of qualifying

Translate every fuzzy word into a number.

| Vague word      | Specific note                                                |
| --------------- | ------------------------------------------------------------ |
| "Generous"      | `48–96px` vertical rhythm; gaps from a `4/8/16/32/64` scale  |
| "Bold headline" | Big Shoulders Display **800**, **all-caps**, ~`-1%` tracking |
| "Subtle shadow" | hard offset, `4px` right / `4px` down, no blur               |
| "Smooth motion" | `200ms`, `cubic-bezier(.2,.8,.2,1)`, transform-only          |

### 3. Capture each category precisely

- **Color** — name + hex + _role_ (primary / ground / accent / text). Note where it
  may NOT appear.
- **Type** — family, weight, case (caps / title / sentence), size, line-height,
  letter-spacing. Note the pairing logic, not just the font names.
- **Spacing / layout** — the scale you're using and the grid; document gutters and
  max-width as numbers.
- **Components** — every state and variant: default / hover / focus / active /
  disabled, plus empty and error. A button without its states is half a note.
- **Texture / motif** — name the recurring graphic and list _every_ place it reappears.
- **Motion** — property, duration, easing, trigger.
- **Accessibility** — contrast ratios, focus-visible style, min tap target (≥44px).

### 4. Write decisions as rules + exceptions

"Buttons are always Douglas fir + gold offset shadow" is reusable. "Sometimes a
lighter one looks nice" is not. If there's an exception, name the condition for it.

### 5. Record the "don'ts"

Anti-patterns and edge cases are as valuable as the good decisions — they stop the
next person from quietly breaking the system.

### 6. Tie it back to the concept

End each note by linking to the 3 brand adjectives / metaphor. If a detail can't
serve them, question why it exists.

### Checklist for a design note

- [ ] Concrete value present (no lone adjectives)
- [ ] The _why_ / which quality it serves
- [ ] Written as a reusable rule
- [ ] States & variants covered
- [ ] Exception / anti-pattern noted
- [ ] Token/variable name assigned (so code can reference it)

---

## Part B — Writing HTML, CSS, and TS for humans

Code is read far more often than it's written, and your design notes _contain_
code. Optimize for the next reader: group related things, separate unrelated
things with whitespace, and make the cascade predictable.

### HTML

- Use **semantic elements** (`<article>`, `<nav>`, `<section>`) over `<div>` soup.
- Keep a **consistent indent** and **blank line between logical sections**, with a
  short comment labeling each block.
- Put styling hooks on **`data-` attributes or classes**, not inline styles.
- Include **accessibility attributes** (`aria-*`, labels, alt) — they document intent.

```html
<!-- Subscribe card -->
<article class="card" data-component="stop-card">
    <span class="badge" aria-hidden="true"></span>
    <div class="card__body">
        <p class="eyebrow">STOP 07</p>
        <h3 class="card__title">[Farm Name]</h3>
    </div>
</article>
```

### CSS — `@layer` + nesting

Use `@layer` to declare the **order of the cascade** once, so specificity is
predictable and you never fight `!important`. Use **nesting** to keep related rules
together and mirror the markup — but keep depth shallow (≤ 2–3).

```css
/* Declare cascade order: later layers win */
@layer reset, base, tokens, layout, components, utilities;

@layer tokens {
    :root {
        --fir: #1e3a28; /* primary */
        --gold: #d29224; /* accent fill */
        --kraft: #c8a57d; /* cards/bags */
        --space-6: 2rem;
    }
}

@layer components {
    .card {
        background: var(--kraft);
        padding: var(--space-6);

        .card__title {
            font-weight: 800;
        } /* related rule, nested */
        &:hover {
            transform: translateY(-2px);
        }
    }
}
```

- One concern per layer; read top-to-bottom like a table of contents.
- **Blank line between component blocks**; no blank line inside one tight rule.
- Comment each section with the _design note_ it implements.

### TypeScript — whitespace as grouping

Use blank lines to **cluster related functions/types** and to **separate the
clusters**. A predictable top-to-bottom order keeps files skimmable:

1. types / interfaces
2. constants
3. helpers (grouped, one blank line between groups)
4. main exported function
5. exports

```ts
// ---- Types -----------------------------------------------------------
interface Stop {
    id: number;
    farm: string;
    elevation: number;
}

// ---- Constants -------------------------------------------------------
const STOPS_PER_ROUTE = 7;

// ---- Queries ---------------------------------------------------------
function nextStop(current: Stop, stops: Stop[]): Stop {
    const idx = stops.indexOf(current);
    return stops[(idx + 1) % stops.length];
}

function formatElevation(stop: Stop): string {
    return `${stop.elevation} m`;
}

// ---- Export ----------------------------------------------------------
export { nextStop, formatElevation };
```

- Group related functions together, **separate groups with a single blank line**,
  never two or more.
- Section comments (`// ----` ) act as visual headings.
- Small, single-purpose functions; avoid deep nesting (early `return` instead).
- Let **whitespace carry the structure** so the reader sees the grouping before
  reading a word.

### General code readability

- [ ] Related code visually grouped; unrelated code separated by whitespace
- [ ] Section comments mirror the design-note headings
- [ ] No magic values — pull them into tokens / constants
- [ ] The next reader can follow the structure without scrolling back and forth

---

## The through-line

A good design note and a good code file share one habit: **group related things,
name them exactly, and make the structure obvious at a glance.** Whitespace and
specificity are the same idea applied to prose and to code.
