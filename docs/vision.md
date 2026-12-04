# Vzdělej.se — Vision

**Date:** 2026-12-04
**Status:** Proposal, based on desk research (sources at the end). Open decisions are listed in
[roadmap.md](roadmap.md#open-decisions).

## One line

**Formulas that make sense.** A Czech high-school student who was handed a formula without a
reason watches it emerge under their own hand, and only then gets its name.

## The problem

Czech students are taught math and physics as formulas to memorise and apply. When one topic
does not click, the student has four options today, and none of them fixes "the formula is magic":

| Option | What it does | Why it doesn't fix the problem |
|---|---|---|
| ChatGPT, Photomath | Gives the answer and the steps instantly | Steps are still the formula applied; the "why" is text, and the student skips trying |
| Khan Academy CZ, Umíme to | Videos, drill with instant feedback | Practises the procedure; assumes the concept already landed |
| PhET simulations (Czech) | Free, excellent manipulables | No lesson around them; the student has to know what to look for |
| Tutor | Works, human | 300–600 Kč per hour; not available at 22:00 the night before the test |

The demand is real:

- **Maturita math:** in spring 2025, 12.4 % of first-time takers failed the math didaktický
  test. At gymnázia it was 3.7 %, at SOU almost one third, in nástavbové studium 47 %
  (MŠMT). Math is optional, and only about 19 % of students choose it, partly out of fear.
- **PISA 2022:** Czech math results were the weakest since 2003, and high math anxiety is
  associated with lower scores (MŠMT secondary analysis).
- **AI is already the default helper:** Czech surveys report 45 % to 90 % of students use AI
  for school, with ChatGPT first and math solvers close behind (ISIC, Nekrachni). The
  question is not *whether* students get answers but whether they understand them.
- **Parents pay for this:** the tutoring market runs at roughly 300–600 Kč per hour
  (Superprof average 345 Kč).

## The idea that differentiates

**Derive, then name** (from `docs/superpowers/specs/2026-08-02-stage-lessons-design.md`).
A manipulable "stage" stays on screen for the whole chapter. Short beats direct attention:
move this, watch that, what changed? The formula appears last, as a name for a pattern the
student has already seen.

The evidence supports this order:

- **Problem solving before instruction** (productive failure) beats instruction-first in a
  meta-analysis of 53 studies. The effect is g ≈ 0.37–0.58 when the design follows the
  principles closely.
- **Simulations work when they are the centre of a guided activity with prediction**, not a
  decoration next to text. This is the PhET research consensus, though most studies are small.
- **Anxiety interventions** that combine skill-building with emotional support work best.
  This supports the "never lock the door, never shame with a score" rule.

None of the four options above does this in Czech. Brilliant does it in English, for a paid
subscription.

## Who it is for

**Primary: a Czech high-school student (15–19) stuck on one specific math topic.** They arrive
frustrated and low on confidence, often from a search or a link, and they want to understand one
thing tonight. The sharpest version of this student is the **maturita math candidate outside
gymnázium**, where the failure rate is highest.

**Secondary: the teacher who projects a stage in class.** One beat at a time on the projector,
with the class predicting before the reveal. Teachers are also the main distribution channel to
students.

**Paying customer: the parent of a ZŠ pupil before the entrance exam** (about 125 000 pupils a
year). The free audience above is the mission; this one funds it. See [business.md](business.md).

**Not now:** university math, and the five subjects that have no content yet.

## Principles

1. **Derive, then name.** The formula is the last thing on the page, never the first.
2. **Never lock the door.** "I don't know" gets help and a way forward, not a blocked button.
3. **No shaming.** No percentage score or tier that confirms "I'm bad at math". Report what the
   student discovered instead.
4. **One chapter, one aha, 10–15 minutes.** It must fit the evening before a test.
5. **The aha is free, with no login, and works on a phone.** The struggling student will not
   create an account. Only exam prep (practice, plans, school tools) is paid.
6. **Czech conventions.** Decimal comma, `tg`, `⟨a; b⟩`, CERMAT terminology.
7. **Honest site.** Show only what exists. No promised features that are not built.

## What it is not

- Not a drill or test-prep bank. Umíme to and CERMAT's own tests already do that well. Link to
  them after the aha.
- Not an AI chat tutor. ChatGPT already is one; the stage is the thing it cannot give.
- Not a seven-subject encyclopaedia. Breadth comes only after the format is proven.

## How we will know it works

| Level | Measure | Target for the pilot |
|---|---|---|
| Learning | After a chapter, the student can explain in their own words where the formula comes from | 4 of 5 test students, vs. fewer after the matching deck chapter |
| Experience | "Pomohlo ti to?" yes rate at chapter end | Above 70 % |
| Usage | Chapter completion rate (start → final beat) | Above 50 % |
| Reach | Organic search visits to topic pages; teachers who report using it | First 100 visits per week; first 3 teachers |

The targets are starting guesses, to be reset after the first month of real data.

## Current state (2026-12-04)

- **Live, free, no login:** <https://prixedox.github.io/vzdelej-se/>, deployed from `main`.
- **Content:** 41 chapters (25 math, 16 physics) across 35 topics. Only 3 use the stage
  format: `math/quadratic-equations/discriminant`, `math/logarithmic-functions/why-logarithms`
  and `physics/kinematics/velocity-as-slope`. The other 38 use the older deck format, which the
  stage spec calls "a textbook with buttons".
- **Gaps against this vision:**
  - **Empty subjects shown:** the topics page lists five "Připravujeme" subjects with 0 lessons
    (chemistry, biology, informatics, history, geography).
  - **Unbuilt feature advertised:** the landing page promises "3 úrovně obtížnosti", which
    don't exist.
  - **No measurement:** no analytics, no feedback channel, and the stage pilot was never tested
    with students.
  - **Hard to find:** the site lives on a `github.io` subpath and has no search-friendly topic pages.

## Sources

- [MŠMT — Výsledky jarních maturit 2025](https://msmt.gov.cz/ministerstvo/novinar/vysledky-jarnich-maturit-2025)
- [Cermat — Maturitní zkouška (math is not mandatory)](https://maturita.cermat.cz/menu/maturitni-zkouska.html)
- [MŠMT — PISA 2022 secondary analysis](https://edu.gov.cz/wp-content/uploads/2024/12/SA_PISA-2022_infograficke-summary_matematika-prirodoveda-ctenarska-gramotnost.pdf)
- [ISIC — AI používá ve škole 9 z 10 středoškoláků](https://www.isic.cz/clanek/ai-pouziva-pro-skolni-ucely-devet-z-deseti-studentu-ale-pravidla-ma-jen-petina-skol)
- [ČTK — Téměř polovina žáků využívá AI](https://www.ceskenoviny.cz/zpravy/pruzkum-temer-polovina-zaku-vyuziva-umelou-inteligenci-nejcasteji-chatgpt/2633789)
- [Superprof — doučování matematiky, ceny](https://www.superprof.cz/lekce/matematika/ceska-republika/)
- [ČTK — Jednotné přijímací zkoušky 2025, počet uchazečů](https://www.ceskenoviny.cz/zpravy/jednotnou-prijimaci-zkousku-bude-letos-konat-zhruba-o-3300-zaku-vice-nez-loni/2658804)
- [Productive failure meta-analysis (PMC)](https://pmc.ncbi.nlm.nih.gov/articles/PMC10185511)
- [Why teach with PhET (SERC)](https://serc.carleton.edu/sp/library/phet/why.html)
- [Meta-analysis of math anxiety interventions (J. Numerical Cognition)](https://jnc.psychopen.eu/index.php/jnc/article/view/8401)
- [Umíme to — school leaflet with pricing](https://www.umimeto.org/asset/global/img/Umime-informacni-letak-v3.pdf)
- [Brilliant — pricing and plans](https://brilliant.org/help/pricing-and-plans/)
- [PhET — Czech translations](https://phet.colorado.edu/cs/about)
