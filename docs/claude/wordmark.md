# The wordmark

> Moved verbatim from `CLAUDE.md` on 2026-10-09 to keep the always-loaded file short. These rules still apply in full.

- Never re-set the word "proarc" in General Sans as a stand-in for the mark.
  Use the supplied asset, or the plain string "ProArc" in text-only contexts.
- Never place the white mark on a photograph without its black field.
- Never mirrored, flipped, or recoloured. In RTL its position moves; the
  artwork does not change.
- Minimum rendered width 96px desktop, 80px mobile. Minimum clear space 24px.
- **Rendered size is decided (Board 17): 160px desktop / 128 at ≤1024 / 96 at
  ≤780, clear space 25px at 160 and 24px below** — via the `--logo-size-*`
  tokens, never restated locally.
- **The chrome is ground-aware, and since 20 Aug 2026 BOTH halves are.** The
  page ships FIELDED — the safe state — and `js/chrome.js` arms the ink
  states. The open overlay forces the black state by CSS source order in
  `components.css` — keep those rules AFTER the ink ones.
  🔴 **THERE IS NO FIELD ANY MORE — E8.3, 21 Aug 2026 (Mahesh):** *"we can
  make the black box removed everywhere .. even above photographs anywhere
  ..... blackbox can even be removed from behind the hamburger."* The chrome
  wears one of TWO INKS and nothing else. `chrome-ink` and `plate-ink` keep
  exactly their old meaning — the ink state, black strokes and the black
  master — so nothing downstream was renamed; what went is the fielded state
  they used to be the exception to.
  🔴 **EACH HALF ASKS ABOUT ITS OWN INK, BY MAJORITY.** The trigger asks what
  is under the BARS' box, the plate what is under the MARK's box — Session
  XXXV's "the axis is the bars' INK, not the button's box" arriving at the
  question of ground as well as of position. **This closed the trigger's 67px
  straddle**, which was a band-wide answer applied to a corner. The answer is
  a MAJORITY of the ink's own box, so the flip lands at the midpoint of a
  ground crossing rather than at either edge: ink can be wrong over part of
  itself, which a rectangle could not be, and the midpoint is where that
  costs least. A live rect flips with the document, so nothing needs a
  physical left/right — that was only ever true of a test written in
  left/right.
  🔴 **THE TRIGGER'S FIELD OVER MEDIA IS THE INK'S CHIP, NOT THE BUTTON'S
  BOX** (21 Aug, on the live page: *"the box still appears when we scroll
  back"*). The button is 73×67 because it carries §8's clear space as
  padding — four times what three strokes need, reading as a slab on a
  photograph. The chip is painted on `.chrome-trigger__bars::before` at
  `inset: -8px`, so it is 39×33 (**73% less area**), the bars do not move and
  the hit target is still the button. 🔴 **THREE BOX-FREE DEVICES WERE BUILT
  AND MEASURED FIRST AND ALL THREE FAILED:** bare 1.28–2.65:1, white strokes
  + drop-shadow **1.02–2.81:1**, `mix-blend-mode: difference` **1.28–2.11:1**.
  The shadow fails because a 1.5px stroke's halo falls OUTSIDE the stroke, so
  it barely darkens the ground the ink stands on; the blend fails because
  difference against mid-grey returns mid-grey, and photographs are full of
  it. **Do not re-propose any of the three without a number.**
  🔴 **OVER A PHOTOGRAPH THE TWO HALVES PART COMPANY, AND IT IS MEASURED.**
  The literal ruling was built — bare on every ground — and `p33` came back
  at **1.22–2.65:1 against a 3.0 floor** on all four routes that put a
  photograph under the chrome (medians 3–15:1 at the same positions, so an
  average would have shipped it). Both ends of the range sit inside one
  210×99 box, which no single ink survives, **so per-image ink selection does
  not reach it either**. The split is E13.2a's own line: **the PLATE is
  identity and is ABSENT over media (`plate-on-media`); the TRIGGER is
  navigation and keeps a field there (`chrome-fielded`) — the only field left
  on the site.**
  🔴 **THE BUILD SHIPS THE INK, because there is no safe neutral state
  between two of them.** `pages-src/meta.json` already declares each route's
  ground under E1, and `inject-partials` writes `class="chrome-ink
  plate-ink"` onto `<html>` for the paper ones (`generate-projects` states it
  for all 47 records). **It THROWS on an unrecognised ground** — a default
  there is a silently invisible wordmark that passes every structural check.
  A page whose script never runs is correct at its opening, which is where
  the plate is at load.
  🔴 **AND THE MARK'S INK IS ON THE AXIS NOW**, pulled out by its own padding
  exactly as the trigger was in XXXV. The offset was always there; a black
  rectangle sitting on the axis is what hid it. Measured at 1440/1024/780/375:
  `markRight === axisEnd` and `barsLeft === axisStart` at every width, and the
  4px the plate's transparent box bleeds past the edge at ≤780 creates no
  horizontal overflow.
- **E8 IS CLOSED — both masters are supplied, and neither is derived.**
  `images/ui/logo-mark-white.webp` and `-black.webp`, 640×195, pixel-
  registered, 100% pure ink. **Never derive one from the other** with a
  filter, a mask or a blend mode; E8.1's prohibition outlived its open
  action. Two `<img>` in one grid cell, CSS chooses — the white one first and
  unconditional, so a page whose script never runs is still legible.
  🔴 **ProArc's originals are named for the GROUND, not the ink:** `…BL.png`
  holds WHITE artwork, `…WT.png` holds BLACK. Wired up by filename the pair
  ships inverted and vanishes on both grounds while every structural check
  passes. The repo copies are named for their INK, and `p31` §4 samples the
  rendered pixel rather than trusting either name.
  ⚠️ **Every contrast figure ever written for the mark on a photograph is
  now HISTORICAL** — 11.14 / 14.47 / 3.12:1 (20 Aug, the sector pages) and
  1.32:1 (Home's frames). The mark does not stand on a photograph at all
  since E8.3. `p32-mark-on-media.js` is a GUARD, not a measurement: it
  reports *"never lands on media"* on most routes and re-arms by itself.
  **`p33-bare-chrome.js` is the measurement** — it walks every scroll
  position on four routes, forces the chrome present (any upward scroll
  returns it, so every position is reachable), shoots twice, and takes the
  WORST pixel rather than the median. Do not retire either because one
  currently measures little.
  ⚠️ **The mark's proportion is read off the mark.** `js/chrome.js` derives
  the observation band from the img's authored `width`/`height`; it used to
  type `117 / 330`, the first asset's canvas, which the new masters would
  have silently invalidated — a stale ratio throws nothing, it just flips the
  ground and arrival states at the wrong scroll position on all 58 pages.
- **THE FOOTER CARRIES A CLOSING SIGNATURE** (Mahesh, 21 Aug — option B of
  three RENDERED on the live footer). The white master at
  `--logo-size-footer` (220 / 176 / 132), sharing the last row with the legal
  line, on the page's own axis: the footer closes the way the chrome opens,
  apparatus inline-start and identity inline-end. **It is NOT a link** — the
  plate is the Home door and this band already carries Home first, so a third
  route to index.html from one band is noise; `alt=""`, `aria-hidden`, and the
  practice's name is already spoken by the legal line beside it.
  🔴 **THIS REVERSES A REFUSAL IN `partials/footer.html`** written on E13.2a's
  *"identity is made once per page and does not reintroduce itself over the
  argument"*. **That clause is about the FIXED CHROME returning OVER the
  argument while it is being read** — measured on the plate cutting /ajman's
  ledger. A mark in the closing apparatus is after the argument, not over it.
  A refusal can be exactly right about its object and wrong about its scope.
  🔴 **AND IT IS A LINK HOME — reversed the same day** (Mahesh, 21 Aug:
  *"redice the size of footer logo and lonkto home page"*), along with the
  size, 220 → **160/128/96**. My argument for a bare mark was about the LINK
  GRAPH (the band already carries Home; a third route to index.html is
  noise), and the graph was never the question: **a wordmark is the one
  element every reader has been taught to click, so an unclickable one is a
  dead control, not restraint.** It takes a real accessible name — *"Proarc —
  home"*, the practice rather than the destination, because the mark IS the
  practice.
  ⚠️ **`sweep-footer` went 6 → 8** for it: present on every route, the WHITE
  master, the route's own prefix, and a genuine door home. 🔴 **The
  black-master tripwire needed the CLASS in its needle** — `src="…-white.webp"`
  alone matched the CHROME's on-dark master first, so the mutation landed on
  the header, which this sweep never reads, and reported neither a failure nor
  an inert bite. **A mutation that lands somewhere other than where it was
  aimed is indistinguishable from one that worked.**
- **The chrome's INK sits on the content axis** (container edge + gutter,
  the `--chrome-axis` calc) and moves on the LAYOUT's breakpoints (1024/780).
  Never reintroduce a bare-gutter offset or a 1023/767 chrome breakpoint.
  🔴 **INK, not box** — amended Session XXXV, on Mahesh reading the page. The
  trigger's box was on the axis and its three bars were `--chrome-pad` inside
  it, because the trigger inherited the mark's clear space by SHARING A
  SELECTOR with the plate rather than by owing it. §8's clear space is the
  MARK's rule; the trigger is not the mark. The box is now pulled out by its
  own padding — `calc(var(--chrome-axis) - var(--chrome-pad))` — and at ≤780
  `--chrome-pad` narrows to the gutter, because 20 − 24 would put the box at
  −4px and bleed its field off the edge of a page where the trigger never
  retreats. 🔴 **Do NOT move the ink by shrinking the shared padding**: that
  retires §8's clear space around the mark, and every chrome probe on the
  board goes GREENER doing it. `p21` now asserts both halves.
- **The chrome RETREATS (E13.2a, 4 Aug — the first amendment to a signed
  clause).** Past the page's own arrival a downward scroll retires it; any
  upward scroll, any focus inside it, and the open overlay return it. It
  ships PRESENT and the script arms the retreat, so a script that never runs
  leaves a page with its navigation intact. **The reason is measured, not
  stylistic:** permanent chrome covered **4.53%** of all visible text line
  boxes at 1440 and **8.00%** at 375 (trigger), 2.89% and 4.89% (plate), and
  /ajman's authority sentence was severed mid-word at display size. 🔴 **The
  TRIGGER is permanent below 780 — decided against that measurement**, on the
  grounds that the overlay is the only navigation surface.
  🔴 **E13.2b, 21 Aug — BOTH HALVES TRAVEL TOGETHER AND THE TRAVEL IS
  ASYMMETRIC** (Mahesh: *"keep the logo and hamburger longer when scrolling
  (and vice versa appear sooner when scrolling back)"*). The plate joins
  `chrome-retired`; **`plate-away` is DELETED** and the plate is no longer
  keyed on the arrival. **ONE VIEWPORT HEIGHT + 500px of downward travel to
  retire, 24px of upward travel (`--gap-block`) to return** — leaving is
  expensive, returning is cheap, and the ratio is now about 55:1. 🔴 **Raised
  TWICE on 21 Aug, both times by Mahesh reading the built page**: 200px
  (`--gap-section`) → a screen → a screen + 500. A section's gap described a
  gesture rather than a departure; **a screen is the only non-arbitrary
  threshold on this axis** (the reader has replaced everything they could
  see); the 500 on top is the margin he asked for after living with it.
  📌 **The screen is derived and the 500 is INVENTED, and they are two terms
  in the source so that stays legible** — `RETIRE_MARGIN`, named in the file
  exactly as `HYSTERESIS`'s 24 was. The screen term is a **LIVE read of
  `innerHeight`, re-taken by `arm()` on every resize**, because a captured
  constant describes a viewport that is gone after a rotate or a collapsing
  URL bar.
  **The direction is read from the furthest point reached, never from the
  previous frame** — a screen-sized threshold measured frame-to-frame is
  unreachable on a trackpad, and anchoring on the extreme needs no second
  tolerance. *Verified on the page: half a screen down keeps it, past a
  screen retires it, 50px up returns it.*
  🔴 **REMOVING THE FIELD IS WHAT MADE THIS AFFORDABLE — the two halves of
  the 21 Aug ruling are not independent.** Every reason the plate was
  confined to the arrival was a reason about a RECTANGLE: the 146px of a
  339px ledger column on /ajman (*"Habitat Schoo"*, cut mid-word), and the
  boundary a field could not be half of (`plate-away`'s 6px→96px straddle on
  Home). What returns now is a wordmark at the reading size with nothing
  behind it, and over a photograph it does not return at all. **The refusals
  did not get overruled; their reasons expired with the object they
  described** — the register's own recorded failure mode, caught this time by
  re-reading a refusal rather than by tripping over it.
  ⚠️ **`chrome-quiet` ITSELF IS STILL UNTOUCHED, AND THAT IS DELIBERATE** —
  it gates the retreat. Re-keying it on 20 Aug BROKE p14, which samples
  `document.getAnimations()`; p14 is scoped now but the coupling is a
  property of any probe that asks the document.
  🔴 **THE MARK'S SIZE STEP IS GONE, 21 Aug** (Mahesh, on the rendered page:
  *"can we avoid logo resize? anyway it is a disappearing after sometime and
  it is making it look odd now"*). It was 160 at arrival stepping to 96 past
  it, decided 2 Aug. 📌 **THAT DECISION SURVIVED THREE WEEKS ON THE STRENGTH
  OF BEING INVISIBLE:** from 4 Aug the plate was keyed on the arrival, so it
  left the screen before the step and came back after it, and `plate-away`
  then guaranteed the ordering. E13.2b put the plate back on screen through
  the body and the step was rendered for the first time. **One size per
  breakpoint now (160/128/96); `--mark-size-quiet` is deleted.** `chrome-quiet`
  keeps its other job.
  ⚠️ **A helper that forces this state must name EVERY class it is made of**
  — `p24`'s `present()` went stale against `plate-away` exactly as it had
  against `chrome-quiet` in XXXVIII, and reported the plate at ty −98.75 in a
  state called "present". 🔴 **It is written as a POST-CONDITION now, not as
  a list** (21 Aug, after the vocabulary moved a third time): it forces the
  classes and then asserts nothing is off its rest position, naming whatever
  is. A list can go stale in silence; a post-condition cannot. It travels by
  `transform`, never `display` or
  `visibility`, so a retired trigger stays focusable and `focusin` returns
  it. No RTL restatement (the block axis does not flip) and no
  reduced-motion branch (the global clamp makes it instant; the retreat is
  function, and a reader who asked for less motion still wants the words).
  Verify with `_bmad/tools/p24-chrome-retreat.js`, never by eye at one width
  — the trigger's band means the class is ON at 375 while nothing moves, so
  **a class check passes vacuously; assert the computed transform.**
- **The arrival clearance is now ONE TOKEN, `--arrival-clearance`** (P3/H5-c,
  3 Aug), defined in `tokens-layout.css` beside the gap tokens it is made of.
  It replaced sixteen spelled-out `calc()`s across eight stylesheets and
  deleted seven per-page `@media (max-width: 1023px)` blocks — the token
  restates itself, so a page never should. **Never re-spell the calc in a page
  stylesheet.** Deriving it from the PLATE instead was measured and refused:
  plate+clear is 131.7 at 1440 but 117.4 at 1023 and 106.0 at 768, which
  reinstates the narrower-band-gets-less asymmetry H4-c repaired.
- **The rule it carries, for all fifty-eight pages (H2-b, amended H4-c 3 Aug):**
  `--gap-component + --gap-heading`, restated as
  `+ --gap-block × 2` at **≤1023** —
  and **where an arrival's own column runs UNDER the plate, its first ink must
  also clear the plate's bottom edge by the plate's own clear space**
  (`--logo-clear-space-desktop` 25 at 160, 24 below). The clearance belongs to
  **whatever ink arrives first**, not to whatever is set at display size: the
  sector pages arrive on a 12px `.wk-way` label and were the tightest surfaces
  on the site because a list built by looking at headings could not see them.
  An arrival must carry an `--arrival` modifier or the ≤1023 restatement never
  reaches it. **Measure cap ink, not the line box** — the difference is ~15px
  at display size, which is the whole margin in question.
- **1023, not 1024, and `× 2` — both are load-bearing (H4-c).** The rule is
  built out of `--gap-component` and `--gap-heading`, and **those two tokens
  are themselves responsive**: `tokens-layout.css` steps them 64 → 40 at
  **1023**. Keyed at 1024 with a single `--gap-block`, the restatement that
  exists to give the narrower band MORE clearance delivered 152 on one pixel
  of width and **104 across the whole 768–1023 band, against 128 on desktop**
  — and 88 below 767, where every arrival on the site cleared the plate by
  13.8–19.9px against the 24px it owes. **A rule made of tokens inherits
  THOSE tokens' breakpoints.** If you move a gap token's breakpoint, this
  rule has to be re-derived; it is not independent of them.
- **Verify it with `_bmad/tools/p21-arrival-clearance.js`, never by hand at
  three widths.** H2-b checked 1440 / 1024 / 768 and passed, and **all three
  of those widths sit in a pocket where the broken rule looks right, each for
  a different reason** — 1024 is the one-pixel sliver, 768 is inside the
  13px window where the chrome has already stepped to the mobile mark (780)
  but the type tokens have not (767), and 1440 is plain desktop. p21 measures
  both sides of 1024/1023, 781/780/779 and 768/767 on every route, and
  asserts that no arrival steps more than 24px across a single pixel.
  **Home's opening is exempt from the cliff assertion and the reason is in
  the probe** — `.hm-open`'s padding is a clearance FLOOR that the sentence
  floats above via `margin-block: auto`, not the position it takes.
