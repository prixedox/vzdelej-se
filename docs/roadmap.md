# Vzdělej.se — Roadmap

**Date:** 2026-12-04
**Goal:** prove the vision in [vision.md](vision.md) with real students before adding breadth.
Each phase ends with a decision gate. Nothing in a later phase starts until the gate is passed.

`PLAN.md` remains the backlog of lesson-engine feature ideas. This file decides what happens next
and in what order.

## Phase 0 — Honest site, measurable (about 1 week)

Make the live site match what exists and start collecting data.

- **Hide empty subjects.** Remove chemistry, biology, informatics, history and geography from
  `/topics` and navigation until they have chapters. Keep their trees in `src/lib/topics/` so
  nothing has to be rebuilt later.
- **Rewrite the landing page around the promise.** Message: "Pochop vzorce z matiky a fyziky,
  které ti ve škole jen nadiktovali." Remove "3 úrovně obtížnosti". Use the real topic count.
  Put a stage chapter first, so the first click shows the format.
- **Cookie-less analytics.** Use Plausible or Umami; no consent banner is needed. Track
  chapter start, beat reached, chapter completed and drop-off beat.
- **Feedback at chapter end.** Ask "Pomohlo ti to?" (yes or no) with an optional comment.
  It needs a third-party form endpoint, because the site is static.
- **Domain.** Decide whether to buy and point a domain. See [Open decisions](#open-decisions).

**Gate:** the site shows only real content, and the first week of data arrives.

## Phase 1 — Judge the stage pilot (2–4 weeks)

The stage spec's success criteria are technical only. This phase adds the learner test.

- **Who:** 5 students. At least 3 should be from SOŠ, SOU or nástavba, not only gymnázium.
- **Protocol per student, about 40 minutes:**
  1. Ask: "Kde se bere diskriminant?" Record the answer.
  2. The student plays `math/quadratic-equations/discriminant` (stage) while thinking aloud.
     Do not help.
  3. Ask the same question again. Record the answer.
  4. Repeat steps 1–3 with a deck chapter on a different topic as the comparison.
  5. Ask: what was confusing, where did you want to quit, would you use it again?
- **Record:** where they got stuck, whether they could explain the formula afterwards, and the
  time per chapter.
- **Fix** the top 3 problems found, then retest with 2 new students.

**Gate:** if at least 4 of 5 can explain the formula after the stage chapter, and that clearly
beats the deck chapter, stages become the format for all new work. If not, find out why before
building more.

## Phase 2 — Maturita math core in stage format (2–3 months)

Convert the topics that maturita candidates struggle with most, in an order based on demand.

- **Prioritise with CERMAT's katalog požadavků and the Phase 0 data.** Calculus (limits,
  derivatives, integrals) is not part of the didaktický test, so it moves to the end of the
  queue. Verify this against the current katalog.
- **Candidate order:** quadratic functions, linear functions, trigonometric functions,
  exponential functions, sequences, analytic geometry, combinatorics and probability,
  triangles, circles. Quadratic equations and logarithms already have stage chapters.
- **One stage chapter per topic first.** Keep the existing deck chapters as practice after the aha.
- **Search-friendly topic pages.** Give each topic a page title and description that match how
  students search, for example "Diskriminant — odkud se bere a proč funguje".
- **After the aha, link to drill.** Point to CERMAT practice tests and Umíme to instead of
  building a drill bank.

**Gate:** about 8 maturita topics have a stage chapter, and completion and "Pomohlo ti to?"
rates hold at the Phase 1 level.

## Phase 3 — Teachers as the channel (alongside Phase 2)

- **Projector mode:** large type, one beat per screen, keyboard driven. Arrow keys already move
  between beats.
- **Deep links:** a link that opens a chapter at a specific beat, so a teacher can share it.
- **Teacher note per stage chapter:** what to ask before each reveal, and the usual
  misconceptions.
- **Pilot with 3 teachers:** ask the Phase 1 schools first, then collect what they change.

**Gate:** at least 3 teachers use a stage in class and report back.

## Phase 4 — Decide the next bet (after the gates above)

Choose one, based on data, not on all at once:

- **Physics in stage format.** `velocity-as-slope` is the existing pilot. Physics is not a
  state maturita subject, so its audience is mainly gymnázium classes and teachers.
- **ZŠ entrance exam math.** About 125 000 pupils a year sit the jednotná přijímací zkouška,
  a bigger audience than maturita math, but it needs new content at a lower level.
- **Non-developer authoring.** Only if teachers want to contribute. Chapters are TypeScript
  today, so only a developer can write one.
- **Sustainability.** Options: stay free; Creative Commons OER funded by grants (past MŠMT OP VVV
  calls required CC BY or BY-SA; no current call found); school licences like Umíme to; donations. A paywall for
  struggling students conflicts with principle 5 in the vision.

## Out of scope until a gate says otherwise

- New subjects beyond math and physics.
- Accounts, login or server-side progress.
- An AI chat tutor inside the app.
- Difficulty levels, streaks, tiers and other gamification from `PLAN.md`.

## Open decisions

These need a decision from the project owner. The plan works with the defaults shown.

| Decision | Default in this plan | Alternative |
|---|---|---|
| Primary audience | SŠ student stuck on a math topic, maturita first | Gymnázium only; ZŠ entrance exams; teachers first |
| Empty subjects | Hide until content exists | Keep "Připravujeme" visible as a roadmap |
| Domain | Buy one (e.g. `vzdelej.se`, if available) and keep GitHub Pages hosting | Stay on `prixedox.github.io/vzdelej-se` |
| Analytics tool | Plausible or Umami (cookie-less) | None, feedback button only |
| Business model | Free; consider grants later | School licences; donations |
| Old deck chapters | Keep as practice after the stage | Convert all to stages over time; delete |
