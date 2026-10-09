# Build discipline

> Moved verbatim from `CLAUDE.md` on 2026-10-09 to keep the always-loaded file short. These rules still apply in full.

Root `.html` and `projects/*.html` are **build outputs**. Never hand-edit.
Edit `pages-src/`, `partials/`, `src/styles/`, `data/` only, then rebuild:

```
npm run build            # = build:manifest && build:pages && build:projects
```

Two page steps, because there are two kinds of page:

> 🔴 **THE NEXT TWO PASSAGES DESCRIBE A PAGE THAT NO LONGER EXISTS** (4 Aug,
> H14). The client option `index1` was promoted into `index`, and Home's
> second beat lost its drawing with it — the beat is on paper, the
> constellation is gone, and `build/lib/crest.js` and `js/home.js` are
> orphans awaiting the delete pass. **Do not build against the crest or the
> map on Home; /ajman keeps its map.** The reasoning is kept because it is
> the record of two decisions and of a measured refusal, and because the
> shared-datum construction it describes is what the promoted page's own
> closing band was then built on (H13 option D).

**Home's second beat carried a drawing, and `build/lib/crest.js` generates it
from `projects.json`** — one course per record, its width the size of the set
that record belongs to, so the mark's whole silhouette is the portfolio's own
proportions. **A zone with no data is not drawn:** the authored version this
replaced carried an archway for "approvals navigated" and no record holds
approvals data. Its only two invented values — the course height and the mark's
maximum width — are named in the file, as E3.3's footprint is. It carries no
words, no legend and no number; E12 governs display prose, and the Services
precedent is explicit that a drawing may show what prose may not say.

**Its SVG box ends on the ground line** — the bottom pad is half the datum's
stroke, which is all the datum needs not to be clipped. That is load-bearing:
the beat puts the words' column and the mark's box on the same two edges
(`align-items: stretch` + `space-between` in `home.css` §4), so the route
links' rules and the mark's ground read as one horizontal with **no offset on
either side**, and the sentence hangs from the drawing's apex. Restore a pad
there and the shared datum silently becomes near-alignment. The top keeps ten
units — the apex is a mitred point, and a miter runs past the path that closes
it.

> **H10, 3 Aug — the beat is bounded by TWO horizontals, and both are
> asserted now.** `align-items: end` carried the ground line alone and the
> words' 269px column fell 251px to reach it, so the reader met **519px of
> black** after the band's last label. `stretch` + `space-between` keeps the
> datum and adds its twin. **`--fs`-style constants govern here too: 380px is
> the drawing's decided height and it sets the gap between the sentence and
> its route links** — at 520 that gap is 315 and reads as two unrelated
> things; at 270 the mark renders 95px wide. **The approach is measured ink
> to ink**, `calc(var(--gap-section) - var(--gap-component))`, because the
> band already ends with a tail of its own and 200 was being stacked on top
> of it. That one is keyed at **1024, not 1025** — it subtracts the BAND's
> tail and the band wraps at 1023, where the grid below it is keyed to the
> MARK, which is `display:none` until 1025. **Verify with `p9-home.js`, which
> now measures the DRAWN datum line rather than the SVG's box** — written
> against the box it passed a beat pushed 12px off its floor, because the
> words' column stretches to a padded box and the delta stays 0.00.
>
> 🔴 **`p9-home.js` IS NO LONGER THAT PROBE** (4 Aug, H14). It threw on a
> null the moment the drawing left Home, and the file now carries the
> promoted page's own checks — the five full-bleed frames, rule 8 measured
> over text rects, the marker's register and the closing band's geometry, at
> 1440 / 1024 / 768 / 640 / RTL-1440 / a true framed 375 / RTL-375. The datum
> probe is at `983fb3a:_bmad/tools/p9-home.js`. **`p10-home-motion.js` is
> deleted** — Home has no motion of its own now.

Home's data comes from **`build/lib/home.js`** on the same terms: it consumes
`records.js`, `work.js` (the plate) and `districts.js` (the marks) and derives
only what no other surface wants — the rooms' fallback forms and the
selections that end in an ellipsis. **/ajman's comes from `build/lib/ajman.js`**
on the same terms again: the district ledger's blocks and rows, and the marks.
**Services' comes from `build/lib/services.js`**: the range drawn, generated
from the fifteen records that carry a `configuration`. Its level vocabulary is
explicit and **an unrecognised level throws** — a parser that shrugs draws a
building shorter than its record, silently, and a wrong elevation looks exactly
like a right one (E3.7). Basements are drawn below the datum; the footprint is
the one invented value and is identical for every building (E3.3); no height is
ever inferred for a record that holds none (E7.2).
**About's comes from `build/lib/about.js`**, and it is the one page lib that
derives nothing: twenty-eight of the client wall's thirty-two rows have no
record behind them, so the membership is authored in `data/clients.json` and
the lib's whole job is to refuse a wall that disagrees with the site. A mark
file that is absent throws — §1.5a rule 2 bars typesetting a name in place of
a mark, so **a client with no artwork has no row**. A logo on disk that the
data neither ships nor lists in `notShipped` throws, so a new mark cannot be
silently left off. A relation that is not a `projects.json` title throws: the
wall names no building the site cannot show.
E7.3's west-to-east sweep is **not** either page's — it lives in
`districts.js`, because both maps need the identical order and one map derived
twice is how two surfaces start disagreeing about where a building is.

- **`build:pages`** compiles the 11 hand-authored pages from `pages-src/*.html`
  against `pages-src/meta.json`, which is the route contract: every page's
  output path, its ground (E1) and its two nav states. A route declared there
  with no source file is reported as skipped and writes nothing, so a route can
  be decided now and built later. A route may name a shared source via
  `template` (the three sector pages are one `pages-src/_sector.html` by
  decision); `assetPrefix` is derived from the outFile's depth. The Work
  surfaces' data (D1 sector sets, the building noun, row metadata, the search
  island) comes from **`build/lib/work.js`**, which consumes `records.js` and
  never re-derives its rules.
- **`build:projects`** renders the 47 records from
  `partials/project-detail.template.html`. The rules it applies live in
  **`build/lib/records.js`** — the sector mapping, the location display, the
  spec rows, the prose strips, the neighbours — because the Work surfaces want
  three of them too, and a second implementation is how two surfaces start
  disagreeing about one record.

> **The derivatives are a vocabulary, not a pile.** `images.hero` and
> `images.gallery` in `data/projects.json` address images by **slot index**,
> so deleting an unreferenced derivative silently re-points every curation on
> that record — the build refuses rather than shipping the wrong photograph.
> Removing images is a **compaction** (renumber the files, rewrite the
> curation, verify the output is byte-identical), never a tidy-up.

**Which image leads a record is data, not filename order** (`build/lib/images.js`).
`images.hero` names the gallery slot that leads and `images.gallery` names what
ships beneath it; absent, slot 1 leads and the rest follow. Both the pipeline
and the manifest reader honour it, so re-running the image pipeline cannot
revert a curation. The reasons are in `_bmad/…/00i-D1-Curation-Log.md`.

**`build:images` is not part of `build`.** It reads raw sources that are not in
this repository, so running it here processes nothing; it now exits rather than
writing the empty manifest that would silently strip every image from the site.
On a clone, `build:manifest` is the right script.

**`build:band` is not part of `build` either — but unlike `build:images` it
WORKS on a clone.** It writes `band.webp`, the Work surfaces' own derivative:
the hero's frame, uncropped, at 800w. The distinction is the input — it reads
the committed `hero-md.webp` rather than the absent originals, which is what
lets it run anywhere. The reason it exists is measured: the arrival renders 46
photographs, and at `hero-md` that set is **6.79 MB** against the 1.15 MB the
whole page weighed before; at 800w it is 2.45 MB, and `hero-md` stays in the
srcset for the widest tiles. **`thumb` was not an option** — it is a 4:3
machine crop (`fit: cover`, `position: attention`) and the set's whole premise
is that nothing is cropped, so a cropped thumbnail would both misstate the
building's shape and break the row arithmetic, which is computed from aspect
ratios. A downscale of an already-lossy file is acceptable in this direction
only: resampling down averages the earlier encoder's artefacts away. **The
derivative is optional by design** — absent, the manifest omits it and the
markup serves `hero-md`, which is heavier and correct. A missing optimisation
must never fail a build.

> **A green page is not a proportionate one.** Two builds running, the fault
> that mattered most was invisible to every assertion: /ajman's ledger shipped
> at 4,336px against its own ~1,900px arithmetic, and Services' range first
> drew twelve units per storey on a forty-two-unit footprint — a ratio no
> elevation has — and read as a bar chart rather than an elevation sheet. Both
> were found by looking at the rendered page. **Screenshot the finished page at
> full size before calling a screen done**, and look at it as a page rather
> than as a checklist.

> **A generated drawing needs a CONSTRAINT, not an arrangement.** /ajman's
> marks are scattered off `data/districts.json` every build, so anything fixed
> by hand is overwritten by the next building that lands. Three pairs had
> merged into single blobs — the closest 3.2 units apart — under a fully green
> board, because the sweep counted them, sized them, ordered them and named
> them, and **a count cannot see a collision.** The rule now lives in the
> generator (`scatter.minSeparation`), which rejects and re-draws any mark
> landing too close to another **or to the coast**, and throws rather than
> placing an overlapping one. 🔴 **State the rule in the units the fault
> appears in.** A mark is a true 5px at every width, so the drawing scales
> *under* it and an overlap is decided in SCREEN pixels: the ≤639 band renders
> a unit at 0.571px, and a separation that looks generous at 1440 is a blob on
> a phone. `sweep-ajman` therefore asserts the payoff at all four widths by
> name, not once in user units.

> **A reveal needs a rendered "before", and a STICKY element does not get one
> off-screen.** Every drawn surface ships finished and its script *arms* it, so
> a broken script leaves a complete page. That arming is a computed style
> until the element paints — and an ordinary element gets pre-painted while
> off-screen where a sticky one does not. So on a sticky surface the armed
> state must be **re-committed on screen** (remove → force reflow → add →
> force reflow) before the reveal, or every transition collapses: the values
> jump, `document.getAnimations()` reports zero, and the page looks finished
> rather than broken. It costs nothing visible — a browser cannot paint inside
> a task. `js/ajman.js` carries the worked example.

**No page loads anything from a CDN.** v1's GSAP, ScrollTrigger and Lenis are
gone with the scroll-reveal system they drove — R2's motion language is "the
site draws", and a handover package should not depend on three external hosts.
`js/reveals.js`, `js/smooth-scroll.js` and `src/styles/animations.css` are still
in the tree but nothing loads them; a screen that needs one opts in through its
own `pageScript`.

> **`object-position`'s percentage is not a crop centre.** It distributes the
> OVERFLOW, so the visible window's centre lands at `p·(1−w) + w/2` where `w`
> is the crop window as a fraction of the source width. Writing a judged centre
> (0.42) straight into the CSS moved a 4:5 cell 4.5% to the right and cut
> "Ajman" off its own sign. Judged centres live in the punch list's crop table;
> object-positions live in the stylesheet; they are different numbers.

> **The probe harness has two invocation traps, and both read as findings.**
> `probe.js`'s **5th positional CLI arg is the reduced-motion flag, not the
> height** — `node probe.js url script 1440 900` silently runs the page under
> `prefers-reduced-motion: reduce`, so every motion assertion fails with a
> confident, plausible message (p9-home reported the map "armed at load" on an
> untouched Home; it is 45/45). Use `… 1440`, or `… 1440 "" 900`. And the
> Chrome profile is **keyed on the port and persists**, so a stylesheet edit is
> invisible to a re-run on a port used before it: the probe reports the old
> layout and the change looks inert — a 64→128px padding read as unchanged at
> 1440 while the same edit appeared at 1024 and 768. `Network.setCacheDisabled`
> now closes the second one; the first is still positional, so count the args.
>
> 🔴 **AND A THIRD, FOUND 21 Aug (XLI): THE HEIGHT IS AS MUCH A MEASUREMENT AS
> THE WIDTH, AND ONLY THE WIDTH IS EVER DEFENDED.** Every narrow check on this
> project frames the page because headless clamps the viewport at 500px — and
> then passes a height of 900 or 813 without a second thought. **A phone's
> screen is not its viewport.** A 393 × 852 iPhone gives the page **672** after
> Safari's URL bar (96) and toolbar (83). A whole session's mobile decisions
> were taken against 852, and the menu render that was approved promised 147px
> door rows where the device delivers 102 — the change shipped correctly and
> arrived weaker than what was agreed. It matters most wherever a decision is
> about how a FIXED height gets DISTRIBUTED, because there the frame's height
> IS the answer. **Assert the height you obtained, or state which browser
> chrome you subtracted to get it.**

> **A tripwire mutation that no longer matches is invisible in the summary.**
> `--tripwire` corrupts the built HTML to prove the sweep can fail, and it
> reports a *total* failure count — which cannot tell a mutation that landed
> from one that missed. Two crest mutations carried a draw delay in their
> literal and both went stale the moment the choreography was slowed; the run
> would still have said "the sweep can fail". Aim a mutation at what the
> family is actually about — the class, the geometry — never at an incidental
> attribute that rides alongside it.
>
> 🔴 **ALL TEN SWEEPS ARE GUARDED NOW, AND THE MODE IS ON THE BOARD**
> (9 Aug, XXXVII). Four of them — `sweep-about`, `sweep-careers`,
> `sweep-contact`, `sweep-seo` — were bare `.replace()` chains carrying **78
> families that had never been proved to land**, under the verdict
> `failures ? 'Tripwire OK — the sweep can fail.'`: a claim about the whole
> SET, proved by one member firing. **`npm run check` now runs
> `tripwire-chain.js`**, which runs every sweep's mutations to completion and
> requires 10/10 (9/9 until `sweep-footer` joined on 9 Aug). It costs **0.25s** — they are all static, so they run at once.
>
> 🔴 **AND IT IS A CHAIN, NOT A LIST.** Each sweep exits on the FIRST inert
> family, so a dead one behind it is invisible until the one in front is
> fixed: fix, re-run, repeat. Walking it found a second dead family —
> `sweep-seo`'s "no two routes share a description", **dead since `298be40`,
> the same commit that killed `sweep-home`'s E12**. One commit, two files, and
> the board could see neither. Both were literals typed out of the page;
> the seo one is **derived** now, from /about's own description.

> **A BRANCH KEYED ON A FILENAME DIES SILENTLY WHEN THE FILE IS RENAMED, AND
> AN UNBUILT BRANCH HAS NOTHING TO GUARD.** `build/lib/home.js` carried the
> whole second reading behind `if (srcName === 'index1')`. Promoting the
> option to `index.html` turned that branch off, and the build shipped Home
> **missing four of its five bands with an empty services line** — no error,
> because every guard lived *inside* the branch and guards the data it
> builds. stylelint 0, `check:links` 3338/0, `sweep-seo` 31/31, all on a page
> missing most of itself. **A guard placed inside the thing it guards cannot
> report that thing's absence**; assert the PRESENCE of what a branch
> produces, from outside it. And key a variant on what it IS — a route
> contract, a stylesheet list — never on what its source file is called.

> **The manifest trap.** `images/manifest.json` is gitignored and the raw
> sources are not in this repository. `build:pages` does **not** fail without
> a manifest — it silently emits an empty project-data island. Run
> `build:manifest` after every fresh clone; `build:manifest:check` verifies it
> against disk without writing.

> **The declared-width trap.** A column's declared width is not the width its
> content gets, and the difference is invisible in the source. About's 200px
> mark column delivered **174.9px**, then 197.9px, then 200.0px: a
> `padding-inline-end` *inside* the cell (so `max-inline-size: 100%` resolved
> against 176px), auto table layout treating `inline-size` as a **preference**
> and negotiating it down (`table-layout: fixed` makes it exact), and the UA
> stylesheet's `td { padding: 1px }`, which survives a rule that sets only
> `padding-block`. Every static assertion passed at 174.9. **Measure the
> rendered box, never the declared one.**

> **A cap assertion is satisfied by an element of no size.** A probe that
> measures images must force every `loading="lazy"` image loaded first *and
> assert that it loaded*. About's first probe run reported PropertyTech at
> **0.0px tall** and passed "no mark exceeds the 32px cap" on that same
> element in the same run. Same family as `innerText` of a hidden element and
> the unfocused page that fires no focus events.

> **Trimming artwork: the naive trim looks exactly like a working one.** These
> logo files each carry 10–56 disconnected lossy-webp alpha specks at ≤48%
> alpha — invisible on paper, but an any-alpha bounding box stops at them, and
> that is what `magick -trim`, PIL `getbbox()` and sharp `.trim()` all use. Keep
> the union of the alpha-connected components that contain a pixel **above 50%
> alpha**; cropping to the strict 50% box instead slices the letterforms' own
> antialiasing. Re-encode a crop of already-lossy artwork at **q92 with
> `alphaQuality: 100`**, never lossless — lossless re-encodes the artefacts
> faithfully at 2.6× the bytes, and exact alpha is what lets a sweep assert
> that a file's box equals its ink box.
