# Structural rules

> Moved verbatim from `CLAUDE.md` on 2026-10-09 to keep the always-loaded file short. These rules still apply in full.

- Heading levels follow document structure, not visual size. Never skip
  `h1` → `h3`. A large heading that is not the page's top-level heading is an
  `h2` styled at H1 size.
- **The closing band is ONE register site-wide: 32px light** (`--fs-h2` /
  `--fw-light`), on all fifty-four pages that carry it. Its GROUND inverts per
  E1.2 — paper on a black page, black on a paper one — but its type does not
  change with it. Home shipped 700 uppercase until the /ajman build and that
  was a leftover, not a decision.
- **A heading's REGISTER is stated by the page, never inherited.** base.css
  gives `h1` its shape (size, leading) and nothing else; `.t-hero` is the
  uppercase display register and `.t-editorial` the light sentence-case one.
  v1's sitewide `h1 { text-transform: uppercase }` was deleted at the Home
  build — it had been leaking through inheritance onto all 47 record pages,
  which shipped their building names in caps against Screen 04's decided
  register. **A transform is invisible to a textContent probe: verify type
  transforms with a screenshot or a computed-style read, never by asserting
  on text.**
- **On a dark ground, state a heading's colour.** base.css colours every
  heading `--color-ink` and tokens.css lifts only the `.t-*` display classes
  under `.surface-dark`, so a bare `h2`/`h3` on black is #111111 on #000000.
- `text-transform: uppercase` for uppercase. Never type capitals into content.
- Metadata and spec lists are real `<table>` markup with `<th scope="row">`.
- Set `lang` and `dir` on `<html>` and on every inline language switch.
- Never `user-select: none` on content type.
- Respect `prefers-reduced-motion`; no text animates in by default. **The one
  decided exception is the record page's neighbours marker** (P2-b/H5-d): it
  is outline type, and it DRAWS — a `clip-path` wipe, the menu's own
  vocabulary. MVRDV's scale+**fade** was refused because this file's motion
  language rules out decorative fades. Two traps if another surface copies it:
  **never observe the element the reveal clips** (Chrome folds `clip-path`
  into the intersection rect, so the observer never fires), and **`clip-path`
  does not interpolate to `none`** — both resting and armed states must be
  `inset()`.
- No inline `style=""` attributes in `pages-src/` or `partials/` — every
  styled value lives in `src/styles/` where stylelint can see it.
- No numbered markers on non-sequences. No grids of identical cards.

### Two collapses on mobile (≤767px) — intentional, do not "fix" them

- Mega Splash ceases to exist and resolves to H1 (both 34px).
- H3 and Body Large are both 20px, separated by weight (600 vs 300) and space.

### Mobile spacing and type — decided 21 Aug 2026 (XLI), from Mahesh's phone

🔴 **THE INSTRUMENT WAS HIS DEVICE, AND THE DEVICE IS 393 × 672.** Not 375, and
not 852: his iPhone is 393 × 852 and **Safari's URL bar (96) and toolbar (83)
take 179 of it**, so the page receives 672. Every mobile number written before
this session was at 375, and the first half of this session's were taken at
852 — a frame 27% taller than any he has. **Measure at 672, and where a
decision is about how a fixed height is DISTRIBUTED, a taller frame proposes a
distribution nobody receives.**

- **`--lh-hero` 1.15 → 1.25 at ≤767.** Home's opening was crowded in INK, which
  is the only way the complaint is legible: caps are 24.5px at 34px, and 1.15
  left **14.6px between one cap bottom and the next cap top — 60% of a cap
  height** under five full-measure lines of uppercase 600 with negative
  tracking. Now 18.0px, 74%. 📌 **The token reaches exactly ONE element on the
  site** — checked, not assumed: `--lh-hero` is read by `h1` in base.css and by
  `.t-hero`, and all 58 h1s carry a register class, of which only Home's is
  `.t-hero`. ⚠️ `--lh-mega` stays 1.15, so Home's opening and its section
  markers are now the same SIZE in different leadings; the markers run one or
  two lines where the opening runs five, which is the whole reason it matters
  on one and not the other.
- **`--fs-menu-nav` 52 / 44 / 32** — see the token note above. Chosen from three
  sizes rendered at 393 × 672 with nothing written to disk.
- **The menu's rows share the overlay's height at EVERY width.**
  `.menu-nav__list`'s `grid-auto-rows: minmax(76px, 1fr)` and
  `.menu-nav__item`'s flex treatment were hoisted out of `min-width: 1025px`
  and are now stated once. Below 1024 the doors used to hug their 76px minimum
  and the spare height collected into **a 308px void, 36% of the screen**,
  between the nav and the identifiers. 🔴 **The number that approved that
  distribution measured dead space at the FOOT** (21.1% → 3.3%), which
  `space-between` does drive to nothing — nothing measured the gap it opens
  BETWEEN the blocks. A correct number that is not the number the question
  turns on. The 76px floor still holds, so a short viewport degrades to the
  layout this replaced rather than crushing.
- **`.ha-room__names` gets its leading back.** It stepped `--fs-h2` →
  `--fs-body-lg` at ≤767 and left `line-height` on `--lh-editorial`, a display
  leading under body-sized type: fifteen proper nouns at 20/25. Now 20/30.
  **A rule made of two tokens has to move BOTH when it changes register** — the
  same shape as the arrival-clearance rule, in a smaller place.
- **The footer nav breaks 4 + 3, by grid, not by rag.** Seven labels total
  309px against 353px of column, so one row is impossible at any permitted
  spacing — the wrap is structural and only the rag was in question. Left to
  flex it orphans a different link at each width (**5 + 2 at 375, 6 + 1 at
  393**), which is why the break is stated as `repeat(4, max-content)` rather
  than left to what the labels happen to measure. ⚠️ Columns are sized to their
  widest label, so the gaps come out 30 / 25 / 16px rather than even — accepted
  deliberately, determinism over evenness.

**All five are asserted by `p4-mobile`**, which had never been on the board
before this session. Nothing else on the board can see them: `p29 menu` runs at
1440 and cannot see a mobile arrangement, and `p21` reads relations at 375 —
**and a relation is exactly what survives a bad rhythm intact.**
