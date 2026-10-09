# ProArc R2 — Project Rules

This repository is **R2**, a structure and flow redesign. It is standalone.
Ravi's v1 site lives in a different repository and **is not touched at any
stage** — do not import from it, do not diff against it, do not "keep it in
sync". Where R2 and v1 disagree, that is the point.

## The authority

Two documents, in this order:

1. `docs/ProArc-Typography-Guideline-v1.2.md` — **LOCKED**. The system.
2. `docs/ProArc-Typography-Guideline-v1.3.md` — **SIGNED 31 Jul 2026**. The
   extension: clauses E1–E13. Everything in v1.2 still holds except where
   v1.3 explicitly corrects it.

**Read both before writing or changing any CSS, any component style, or any
markup that renders text.** The rules below are the enforceable summary, not
a replacement for them. Layout comes from the screen specs; **words come from
the brand framework**. Neither is overridden by what looks good in a browser.

Design tokens live in `src/styles/tokens.css`. Every type and colour value in
the codebase comes from a token. If a value you need is not a token, **stop
and ask** — do not invent one.

> Tokens added since v1.3 was signed, each a recorded decision rather than a
> build-time value: **`--fs-menu-nav`** (09-menu §5, measured label metrics —
> `--fs-h1` collapses and the nav must not) 🔴 **NO LONGER FIXED ACROSS
> BREAKPOINTS — 52 desktop / 44 tablet (≤1024) / 32 phone (≤780), 21 Aug
> 2026, XLI.** Both steps are on the LAYOUT pair, not the type pair, because
> the overlay's whole arrangement switches at 1025 and its padding at 780;
> keyed at 1023 the single pixel at 1024 would render the mobile overlay in
> desktop's type. ⚠️ **At 32 the nav is SMALLER than `--fs-h1`'s mobile 34,
> which inverts the reason the token was pinned** — that reason was argued
> from label metrics (does CONTACT's 266px fit a 327px column) and was
> correct about fit and silent about air. And the **Board
> 17 brand set** (2 Aug, Mahesh): `--logo-size-desktop/tablet/mobile`
> (160/128/96 — the rendered decision above §8's 96/80 floors, which stay as
> the record) and `--logo-clear-space-desktop` (25px — §8's own
> max(24, cap height) rule overtaking the floor at 160). Anything further is
> a guideline revision.

---

## Hard rules — never violate these

1. **No hardcoded colours.** No hex, `rgb()`, `hsl()`, or named colours
   anywhere except `tokens.css`. Use `var(--color-*)`.
2. **No hardcoded font sizes.** Use `var(--fs-*)`. Font sizes are authored in
   `rem`, never `px`.
3. **The site is monochrome.** The only colour in the interface is
   `--color-signal` / `--color-signal-on-dark`, and it appears **only** in
   form validation states. If you are reaching for colour anywhere else, the
   answer is weight, size, or space.
4. **No italics on content type.** No `font-style: italic`, no `oblique`, no
   `transform: skew()` on text. The oblique belongs to the wordmark only.
5. **No physical direction properties.** The site is bilingual EN/AR. Use
   `margin-inline-start`, `padding-inline-end`, `border-inline-start`,
   `text-align: start`. Never `margin-left`, `padding-right`,
   `text-align: left`, `border-left`.
6. **Never apply `letter-spacing` to Arabic.** It is zero, always, enforced
   globally in `tokens.css`. Positive tracking severs the connecting strokes;
   negative tracking collides them.
7. **Light weight (300) is Latin-only.** Arabic never uses 300; it maps to 400.
8. **No text directly on a photograph.** Use the black panel
   (`--color-surface-dark`). If a full-bleed scrim is unavoidable it must be
   **minimum 60% black across the entire text bounding box plus 24px bleed**,
   with pure `#FFFFFF` text. A gradient that fades to nothing behind the words
   is a bug.
9. **Body text is never below 16px** at any breakpoint. Minimum text size
   anywhere is 12px (13px Arabic), reserved for captions, eyebrows and labels.
10. **No gradient text, no text-shadow, no glow.** No gradient fills on
    headings. No coloured shadows.
11. **Hierarchy never comes from opacity** (§9.16). Size, weight, space.
12. **No border-radius.** No radius tokens exist in the system.

## v1.3 — what the extension adds

Summarised. The clause text governs; read it.

- **E1 — the ground rule.** A band's ground (paper or black) is a decided
  property of that band, not a decoration. **E1.4:** the opening statement
  sits on paper. Do not default a band to dark because it looks better.
- **E2 — the dark role table.** Type roles on black have their own
  assignments. Do not derive them by inverting the light ones.
- **E5 — Arabic on black** has its own clause. It is not "the Arabic rules
  plus the dark rules".
- **E6 / E6.1 — form states and field borders.** The one place colour is
  permitted, and the only place.
- **E7.1–E7.5 — the map.** Every map surface is governed; there is no
  general-purpose map component to reach for.
- **E8 — the inverted wordmark master.** Use the asset. v1 shipped a
  re-derived mark at 2.76:1 because it was eyeballed.
- **E9 / E9.4 / E9.5 / E9.6 — image provenance.** Renders and photographs are
  labelled differently and are not interchangeable. **E9.5:** the Homes print
  comes from the completed residential records only.
- **E10 / E10.1 / E10.2a–c — copy registers.** Developer-marketing register
  is out. Match the register the clause names for the surface you are on.
- **E11 — measure.** Already folded into `tokens.css`: `--measure-body` 55ch,
  `--measure-body-lg` 48ch. A `ch` is the width of a zero, not of a
  character; the old 68ch rendered 80–85 characters.
- **E12 — no quantities in display prose.** "Numbers are for records; names
  are for prose." Three exemptions only: method-"one", years-as-dates, and
  quoted designations. This is why `/ajman` reads *"All but one of Proarc's
  buildings stand in Ajman"* rather than a count.
- **E13.1–E13.4 — menu amendments.** The overlay is the site's only
  navigation surface at every width, with a permanent-field trigger.
  **Amended 8 Aug (09-menu §13):** its centre is a STAGE with five
  occupants — one per door, plus the page the reader is already on at rest
  — and a 2px rail in the gutter that travels one row per step. Every
  string on it is read off the page that authors it by `build/lib/menu.js`,
  which throws rather than shipping a shorter list; **never retype one.**
  The constellation is retired from this surface (Mahesh: nobody could tell
  what it was) and `renderConstellation()` is orphaned by it. ≤1024 is
  unchanged — nav + contact, redistributed, not re-contented.

## Structural rules

Moved to [`docs/claude/structural-rules.md`](docs/claude/structural-rules.md). **Read it before any change to markup, headings, the closing band, layout, or mobile (≤767px) behaviour.** It holds the two intentional mobile collapses (do not "fix" them) and the XLI mobile spacing/type decisions of 21 Aug 2026.

## Spacing — semantic aliases, never raw values

`--gap-inline` (12) · `--gap-tight` (16) · `--gap-block` (24) ·
`--gap-heading` (64) · `--gap-component` (64) · `--gap-section` (200) ·
`--gap-section-major` (280 — statement sections only: mission/vision, closing
CTA; do not inflate every gap).

Container `--container-max` **1120px**, gutters `--gutter-desktop/tablet/mobile`
(80/40/20). Padding `--pad-card` (40), `--pad-overlay-panel` (48),
`--pad-table-row` (12).

The legacy `--space-*` scale in `tokens-layout.css` pre-dates v1.2. It survives
only for the carried `base.css` / `layout.css` primitives. **New R2 CSS uses
the aliases above.**

## Accessibility

WCAG 2.1 AA is the floor: 4.5:1 body, 3:1 large text (24px+, or 19px+ at 700).
Every permitted pair is already measured in §5 of the guideline. **If you
introduce a new text/background pair, measure it and add it to §5.** Contrast
over photography is measured against the lightest patch inside the text box,
never the image average.

Never signal meaning with colour alone. Nav active = weight 700 + underline.
Inline emphasis = weight 600, no colour. Errors = colour + text string + 2px
inline-start rule.

## The wordmark

Moved to [`docs/claude/wordmark.md`](docs/claude/wordmark.md). **Read it before placing, sizing, colouring or touching the logo/wordmark in any way.** It holds the rendered sizes (Board 17), clear space, field and inversion rules.

## Build discipline

Moved to [`docs/claude/build-discipline.md`](docs/claude/build-discipline.md). **Read it before editing anything — root `.html` and `projects/*.html` are build outputs, never hand-edit; edit `pages-src/`, `partials/`, `src/styles/`, `data/` and run `npm run build`.** It holds the page steps, the `build/lib/*` generators, image/data rules and the no-CDN rule.

## Fine-tuning runs — a different loop, and it is a RULE

**Standing rule, Mahesh, 8 Aug 2026.** When the work is *fine-tuning a
surface that already exists* — polish, "move this / remove this / tighten
this", or the second and later iterations of a new page — the full ceremony
below is **not** run per change. It is run once, at the end of the run.

The canonical rule is `_bmad/wds/D-UX-Design/00-Fine-Tuning-Loop.md`. **Read
it before starting a tuning session.** The enforceable summary:

- **Three tiers — state which one you are running, before you run it.**
  `JUST DO IT` (edit → build → hash-check, ~20s) · `TUNE` (the loop, ~60–90s
  to a picture, the default) · `FULL` (everything below — new surface, token
  change, or blast radius greater than one page).
- **Paid once per run, never per change:** the server stays up, Chrome stays
  warm on the surface, and Saga and Freya are spawned once and *continued*
  rather than respawned.
- **Per change:** edit the true source (never the generated `.html`) →
  rebuild → 🔴 **hash-check that it took effect** → 🔴 **`npm run
  check:fast`** → shoot the affected band → stop. Those two red steps are
  four seconds together and are never dropped.
- **Saga and Freya run in parallel with the edit, never in front of it.**
  Nothing Mahesh is waiting to see is gated on an agent returning. Freya's
  render-then-propose mode answers *"what should this be"*, not *"is this
  right"*.
- **Every ~5 changes, or at any pause:** `npm run check:changed`.
- **At the close:** full board, doc pass, **both repos** committed.

🔴 **Batching small changes is NOT the optimisation and was ruled out** — a
tuning change is not decided until it is seen, so batching ten decides nine
blind. The cost is moved out of the loop, not gathered up inside it.

## Checking your work — the board, and how fast it is

Moved to [`docs/claude/checking-your-work.md`](docs/claude/checking-your-work.md). **Read it before running or adding probes.** Quick reference: `npm run serve` (127.0.0.1:8765), `npm run check:fast` (~1s, run constantly), `npm run check:changed`, `npm run check` (~105s, before every commit).

## Before you finish any UI task

Run through this list and state the result:

1. `npm run check` passes — **60/60 in ~105s**. (`npx stylelint "src/**/*.css"`
   alone is assertion 1 of 60.) It moved 59 → 60 on 21 Aug (XLI) when **`p4
   mobile`** registered — **the site's only dedicated MOBILE probe, and it had
   never once been on the board.** It threw from `6d8e968` (7 Aug) onward and
   `00u` carried it as *"a null-guard — repair before pinning"* for thirteen
   sessions. 🔴 **It was not a null-guard: four selectors died in that one
   commit** (`[data-frame]`, `.wk-row__thumb`, `.wk-room__table`,
   `.wk-table__row`) and line 25 was merely the first the interpreter reached.
   **A throw names the first dead selector and nothing about how many stand
   behind it** — so a throwing probe's repair cost cannot be read off its stack
   trace. Two assertions were **deleted rather than re-aimed** (the standing
   frame and its thumbnail stopped existing), and the old *"rows fall to one
   column"* would have **asserted a fault as the rule**, since the set goes
   deliberately two-up below 767. **16 → 25 assertions**, every payoff
   inverted independently before pinning; it runs inside p33's floor and costs
   no wall time.
   🔴 **ITS HOME/MENU BLOCK FRAMES AT 393 × 672, AND BOTH NUMBERS ARE
   MEASUREMENTS.** It framed at 900px tall for one hour and reported 159px
   menu rows where the device gives 102. Mahesh's iPhone is 393 × 852 and
   Safari's URL bar (96) and toolbar (83) take 179 of it. **The width was
   obtained honestly — the iframe exists precisely because headless clamps at
   500 — and the height was assumed.** Same fault, one axis over, and it made
   a shipped change arrive weaker than the render he had approved. **Never
   frame a phone check at a screen height; frame it at what the browser
   leaves.** It moved 58 → 59 on 21 Aug (E8.3) when
   **`p33 bare chrome`** registered — **the check that decided the design**,
   and now the board's FLOOR at ~76s against p21's ~59s, so it sets the wall
   time. p31 moved 22 → 26 per route (the field assertions inverted, plus the
   plate's absence over media), p24 39 → 38, p32's pin 6 → 9.
   🔴 **p33's arity is FIXED BY CONSTRUCTION and that was a repair**: its
   first two board runs printed 150 and 151, because the count came from a
   live walk. It now emits exactly nine assertions per position, eight
   positions per route, padding the sample if the risk list is short — a line
   whose arity drifts cannot be pinned in either direction.
   It moved 52 → 58 on 20 Aug (E8's close) when
   **`p31 plate ground`** registered on five routes — paper, a declared black
   band and a record page, because the answer differs by ground — and
   **`p32 mark on media`** on one. p32 is `browser: true` though it is not a
   probe.js child: it spawns Chrome six times and must count against the
   concurrency cap. It runs 31.9s inside p21's 59.3s floor, so it costs no
   wall time. 🔴 **This line read 48 while the board ran 49** — the
   exact decay it warns about two paragraphs down, found 8 Aug (XXXIII). It
   moved to 50 on 9 Aug (XXXVII) when **`tripwire chain`** registered, and to 51
   the same day (XXXVIII) when **`sweep-footer`** did — the footer had been
   asserted NOWHERE: `.site-footer` appeared on eight lines across all 76 files
   in `_bmad/tools/` and not one of them read `.site-footer__list` or `__nav`,
   so six navigation links on 57 routes could be dropped and ship green.
   It moved to 52 the same day when **`p30-search-fuzzy`** registered with the
   search's fuzzy fallback.
   The number moves when a probe is added; it was 45
   before the menu re-cut registered `p29-menu` three times (8 Aug), 43
   before /about's re-cut registered `p16-about-rtl` and added
   `p28-about-placeholder` (7 Aug), 32 before Session XXVII registered ten
   files that had never run, 27 before the Work surfaces' set landed, and
   this line had been reading 24 since well before that.

   🔴 **`p29-menu` is the first check that ever OPENED the overlay** — the
   site's only navigation surface (E13.1), on all fifty-eight pages, with
   no rendered coverage in the state a reader uses it in until 8 Aug. p24
   reads the trigger's retreat while CLOSED, probe.js gates on the trigger
   existing, sweep-careers reads the `<nav>` as TEXT. The fault it now
   guards — four doors reaching two distinct centres — was green for as
   long as it existed. **Ask of any surface: is there a check that puts it
   in the state a reader meets it in?**

   📌 **`p16` is the whole lesson in one file.** It had been green with seven
   assertions the entire time and could not be registered because it printed
   **no count** — the board matches on arity, and *"nothing FAILED"* is not a
   claim about how much ran. One line put it on. It sat off for four
   sessions after being identified. **A stale count here trains a reader to ignore the
   line**, which is the same failure `sweep-pins` reports for documents.

   🔴 **AND 32 → 43 WAS NOT TEN NEW PROBES — IT WAS TEN THAT ALREADY EXISTED
   AND WERE NEVER REGISTERED.** 24 of 39 probe files were off the board;
   among them sat 460 already-green assertions and **two live reds**
   (`sweep-services` 80/81 for three commits, `p17-contact` 39/40). **Read
   the board's LIST, not its verdict** — a check that is absent reports
   nothing, and nothing looks exactly like green. `00u` §1.0a is the full
   inventory, including the **13 files still off the board**, which are not
   one kind: four assert a *deleted* design (dead, not red — do not
   register), two *throw*, seven untriaged.
2. No new hardcoded hex, px font-size, or physical margin/padding/border.
3. Any new text/background pair has a measured contrast ratio.
4. Checked at 375px, 768px and 1440px.
5. Checked with `dir="rtl"` and `lang="ar"`.
6. Zoom to 200% at 1280×720 produces no horizontal scroll.
7. **Look at the page.** Screenshot it at full size and read it as a page, not
   as a set of assertions. Three builds running, the thing that was wrong was
   green in every check: a marquee-ratio drawing that read as a bar chart, a
   heading whose box cleared what its ink did not, a mark column 25px short.

## Asking rather than guessing

If a design need is not covered by the guideline, do not improvise a value.
Say what is missing and ask. The specification is versioned; extending it is a
deliberate act, not a build-time decision.
