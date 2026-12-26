---
paths:
  - "**/*.html"
  - "css/**/*.css"
  - "js/**/*.js"
---
<!-- Copy of davidcasr-design-system/guidelines/design-system.md. Change it
there first. css/tokens.css is that repo's build/css/tokens.css: never edit
it here. -->

# davidcasr design system — shared rules (v1.0)

The rules for everything published under the davidcasr personal brand.
Change them in davidcasr-design-system first, then mirror them here.

## Tokens (`tokens/*.json` in davidcasr-design-system → `css/tokens.css` here)

- Surfaces: `--black` (page), `--black-hero` (hero only), `--black-2` /
  `--black-3` (alternating sections, cards), `--black-4` (dividers, tag
  fill), `--black-5` (neutral control borders), `--nav-bg`
- Accent: `--orange`, `--orange-2` (hover fill, project tags),
  `--orange-dim` (soft fill), `--orange-bd` (soft border), `--on-orange`
  (text on an orange fill)
- Text: `--white` (main), `--white-dim` (paragraphs, secondary),
  `--white-faint` (decorative metadata only)
- Type: `--fd`, `--ff`, `--mono`; `--fs-hero`, `--fs-hero-long`, `--fs-title`
- Layout: `--container`, `--gutter`, `--gutter-sm`, `--section`, `--section-sm`
- Motion: `--dur-fast`, `--dur-lift`, `--dur-base`, `--dur-line`,
  `--dur-nav`, `--dur-reveal`
- Terminal: `--term-*`

A raw color (hex, `rgb()`, `rgba()`), font family or transition duration in
the CSS or HTML is a bug: use the token, or add one in the design system,
regenerate and copy the build. Font sizes and spacing without a token stay
literal, within the scale below.

## One accent

- Orange is the only accent. It means one of three things: the brand, an
  action, or the active / current item. Anything else is black or white.
- No second accent, no gradient outside the logo.
- Pure white is only `--on-orange`; pure black is never used.
- `--term-*` colors live inside the terminal window and nowhere else. Red,
  yellow and green are window controls and syntax, not site-wide states.

## Typography

| Family | Used for | Style |
|---|---|---|
| Red Hat Display (`--fd`) | Names and headings | 600–900, tight tracking (-0.01 to -0.04em) |
| Red Hat Text (`--ff`) | Paragraphs, publication titles | 400–600, 14–22px, line-height 1.45–1.8 |
| Red Hat Mono (`--mono`) | Labels, metadata, tags, buttons, nav, terminal | Uppercase, tracking 0.06–0.2em, 10–14px |

- Never a fourth family.
- Mono keeps its case only for handles, institution names and terminal text.
- Hero title: two lines, the second one in orange.
- Every section opens with a `.label` (18px orange rule + mono uppercase).

## Shape and depth

- Square corners everywhere. Two exceptions: dots (`50%`) and the terminal
  window (`--term-radius`).
- Depth comes from alternating surfaces and 1px lines, never from shadows.
  Two exceptions: the terminal (`--term-shadow`) and the timeline dot's
  `--orange-dim` halo.

## Motion

- Hover answers with color, a drawn orange line, or a shift of at most
  12px. No scaling, no bouncing.
- Hover is never the only path to information — it must also work on tap.
- Continuous animation only on the status dot, the scroll cue and the
  terminal.
- New motion must collapse under `prefers-reduced-motion`.

## Logo and icons

- The mark is `</>` folded into two orange chevrons and a slash. Use the
  files in `images/` — don't redraw, recolor or add effects.
- UI icons: inline SVG, 24×24 viewBox, outline, `stroke="currentColor"`,
  width 1.6, round caps and joins. Social marks are filled with
  `currentColor`. Arrows in links are the `→` character in mono.

## Voice

- First person, direct, concrete. Terminal references are a wink, not the
  whole joke.
- The site is bilingual: every visible string exists in `data-es` and
  `data-en`, unless it reads the same in both.

## Accessibility

- Text that carries information needs 4.5:1. `--white-faint` reaches only
  ~3.3:1: decorative metadata only, never a sentence or an action.
- Don't dim text with `opacity`; pick a text token.
- New mono text is at least 10px.
- Visible `:focus-visible` on every interactive element: 2px `--orange`,
  offset 2px.
- Color never carries meaning alone.

## Known debt (v1.0)

Measured on davidcasr.github.io when the system was extracted. It is
documented, not approved: don't copy it into new code, and don't report it
as a new violation.

- `--on-orange` over `--orange` is 3.8:1 (`.btn-orange`, `.nav-cta`), and
  3:1 on hover. `--black` over `--orange` would be 5.3:1.
- `--white-faint` on informative text: `.exp-period`, `.edu-note`,
  `.proj-type`, `.pub-year`, `.pub-venue`, `.cc-label`, `.social-label`,
  `.footer-copy`, `.timeline-label`.
- Text dimmed with opacity: `.proj-num` (1.9:1), `.step-num` (2.3:1),
  `.edu-year` (3:1).
- Mono text at 8–9px: `.proj-status`, `.proj-num`, `.proj-type`,
  `.proj-tag`, `.edu-year`, `.edu-badge`, `.pub-link`, `.lang-toggle`,
  `.hero-scroll span`.
- No `:focus-visible` styles and no `prefers-reduced-motion` support.
