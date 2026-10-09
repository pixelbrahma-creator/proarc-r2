# Checking your work — the board, and how fast it is

> Moved verbatim from `CLAUDE.md` on 2026-10-09 to keep the always-loaded file short. These rules still apply in full.

```
npm run serve            # 127.0.0.1:8765 — every probe needs an HTTP origin
npm run check:fast       # the 8 static checks, ~1s. Run this constantly.
npm run check:changed    # + the probes your diff implicates
npm run check            # everything, in parallel. ~105s. Before every commit.
```

**The cost was never the checking, it was Chrome starting.** Measured: the
twelve static checks total **~3s**; the browser probes total **~330s** and were
run one after another for no reason but that a shell loop is written that way.
They are independent, so `board.js` runs them concurrently on assigned ports and
the board's floor is now its slowest single check (**p33, ~76s** since 21 Aug;
p21's ~59s until then) rather than the
sum — **105s wall for 540s of work at 60 checks** (62s/334s/43 when this was
written), which is *faster* than the
32-check board it replaced.

> 🔴 **DO NOT JUDGE THE BOARD'S RUNTIME FROM ONE RUN.** Session XXVII's first
> 43-check run took **1,399s**, with `p11` and `p21` — files nothing had
> touched — **21–27× slower**. That reads exactly like "the new checks broke
> the board." It was **contention**: 40 Chrome processes and load average 29.6
> on the machine. Two clean re-runs gave 61.7s and 64.6s. Before believing a
> slow board, check `uptime` and `ps aux | grep Chrome`, and kill orphaned
> probe instances with `pkill -f "remote-debugging-port="`. **One timing
> measurement cannot separate contention from regression** — the same rule
> this project already applies to flake attribution.

> 🔴 **EVERY BOARD LINE MUST BE PINNED TO AN ARITY, AND SEVEN WERE NOT**
> (9 Aug, XXXVIII). `board.js` judges a check two ways —
> `okCode = code === 0` and `okText = !check.expect || check.expect.test(out)`
> — and **`expect: null` makes the second unconditionally true**, collapsing
> the whole verdict to the exit code. `probe.js` ends with
> `.then(v => { console.log(v); process.exit(0) })`: **it exits 0 whenever the
> script RETURNS**, however many FAIL lines it printed. So a line declared
> that way can only go red if Chrome dies. Seven were — `p24` × 5 routes,
> `p12`, `p23` — **239 assertions behind a verdict that only detected a
> crash**, and two of them were failing on the committed tree while the board
> printed `ok`.
>
> 🔴 **AND NONE OF THE THREE COULD BE PINNED, BECAUSE NONE PRINTED A COUNT.**
> That is `p16`'s recorded lesson one level out: the board matches on ARITY,
> and *"nothing FAILED"* is not a claim about how much ran. **A probe that
> emits no count line cannot be registered honestly — write the count first,
> then the pin.** Proved closed by inverting `p24`'s payoff assertion in a
> scratchpad copy: exit is still 0, the count line reads `39 passed, 1
> FAILED`, and the board line now reads FAIL.
>
> 📌 **A pinned line needs its VOID path to report too.** `p24` returned a bare
> array on a viewport mismatch — fine while it was unpinned, useless once
> pinned, because the line could not say why it produced no arity. It now
> emits a count naming the cause, which is how the first pinned run reported a
> **port collision** (24 orphaned Chromes, `innerWidth=768` on a check asking
> for 1440) instead of an inexplicable blank.
>
> 🔴 **AND REGISTRATION IS NOW THE GATE, NOT REVIEW.** Pinning the seven was
> the repair; it is not the fix. `board.js` refuses to run at all if ANY check
> carries a falsy `expect` — it names every offender and exits **2**. It
> refuses at registration rather than at run time, and it refuses the WHOLE
> run rather than dropping the offending line, because a board that silently
> ran 51 of 52 is the same class of fault one level down. Proved: nulling
> `sweep-footer`'s expectation in a copy prints the name and exits 2.

> 🔴 **`--changed` NARROWS, IT NEVER QUIETLY COVERS LESS.** Each check declares
> the source paths that can move what it measures, and the skipped set is
> **printed by name on every run**. That declaration is a hand-written list —
> this project's recorded blind spot — so it **fails safe**: a changed file that
> matches no check's declared scope makes the board run *everything*, because an
> unclassified file has an unknown blast radius. **Run the full board before
> committing** regardless; `--changed` is for the loop, not for the gate.
>
> 📌 Both bugs found while building it were invisible in the verdict and obvious
> in the list it prints — a mis-parsed `git status` line left `rc/styles/…` in
> the set, tripped the fail-safe, and the board stayed correct while the
> derivation was broken. **Read the list, not just the verdict.**
