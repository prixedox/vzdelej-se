# Vzdělej.se — Business plan: 100 000 Kč per month

**Date:** 2026-12-04
**Target:** 1.2 million Kč revenue per year, which averages 100 000 Kč per month. Revenue is
seasonal: most of it arrives January to April, before entrance exams and maturita.
**Status:** Proposal from desk research. Every price and conversion rate is an assumption to
test, not a measurement.

## The short version

- **Who pays:** parents, before their child's exam.
  - **Entrance exams:** about 125 000 pupils sit the jednotná přijímací zkouška every April,
    and math is part of it.
  - **Market price:** parents already pay 2 600–6 300 Kč for a prep course.
- **What they buy:** a 990 Kč season pass, "Přijímačky z matiky s pochopením". It gives
  stage chapters that explain each task type, CERMAT-style practice with an explanation after
  every mistake, and a plan to the exam date.
- **The second revenue lane:** maturita math (690 Kč pass) and school licences (15 000 Kč per
  school per year).
- **What stays free:** the "aha" chapters. They bring people in through search and teachers,
  and they keep the mission.
- **Realistic timeline:** 100 000 Kč per month on average in the 2029 season if each gate passes.
  The 2027 season (April 2027) is too close to sell a product that does not exist yet.

## The market

| Segment | Size per year | What they pay today | Source |
|---|---|---|---|
| ZŠ pupils sitting entrance exams | about 124 650 (2025) | Courses 2 600–6 290 Kč; mock exams 200–400 Kč; Scio online math 650 Kč | ČTK; Deník price surveys; Scio; prijimacizkousky.cz; Doctrina |
| Maturita math candidates | about 14 900 (2025) | Tutoring 300–600 Kč per hour | MŠMT; Superprof |
| High schools (SŠ) | 1 328 schools, 514 881 students | Umíme to: about 80 Kč per student per year (older leaflet example) | ČSÚ; Umíme to |

**Why entrance exams first, not maturita:** the entrance-exam cohort is 8 times bigger. Every pupil
takes math. The parent is the buyer, the deadline is fixed, and there is already a habit of
paying. Maturita math is optional and the cohort is small.

**This changes the vision.** [vision.md](vision.md) put ZŠ entrance exams in "Not now". For a
100 000 Kč business they become the main paid product. The stage format suits entrance-exam math
well: word problems, percentages, ratios and geometric constructions are exactly where
"formula is magic" hurts.

## Revenue model

| Lane | Product | Price | Buyer | When |
|---|---|---|---|---|
| A | Přijímačky season pass | 990 Kč once, valid until the exam | Parent | Sales Oct–Apr, peak Jan–Mar |
| B | Maturita math pass | 690 Kč once, valid until the exam | Student 15+ or parent | Sales Jan–May |
| C | School licence: projector mode, teacher notes, class links | 15 000 Kč per school per year | School (ředitel) | Sales Sep–Nov, with budgets |
| — | Free aha chapters | 0 Kč | Everyone | Always |

The pricing reasoning:

- **Lane A:** below every course on the market (2 600 Kč and up), above Scio's 650 Kč video
  course, and about two tutoring hours.
- **Lane C:** a flat price is simpler to sell than per-student pricing. For a school of 300
  students it is 50 Kč per student, under Umíme to's example.

### The math to 1.2 million Kč a year

One possible mix, for the third season (2029):

| Lane | Volume | Revenue |
|---|---|---|
| A — Přijímačky pass | 800 passes × 990 Kč | 792 000 Kč |
| B — Maturita pass | 400 passes × 690 Kč | 276 000 Kč |
| C — School licences | 15 schools × 15 000 Kč | 225 000 Kč |
| **Total** | | **1 293 000 Kč (about 108 000 Kč per month)** |

The funnel this needs, for lane A alone:

- **Paid:** 800 passes is 0.64 % of the yearly entrance-exam cohort.
- **Free users needed:** freemium edtech converts roughly 2–6 % of users to paid. At 3 %,
  800 sales need about 27 000 free users, or about 1 in 5 pupils in the cohort.
- **Hardest part:** reaching that many users. Search, teachers and parent communities must
  do most of the work; paid ads are the fallback. Channel plan: [growth.md](growth.md).

Payment fees take a few percent. 1.2 million Kč is below the Czech VAT registration threshold
(2 million Kč since 2025; verify with an accountant). Income tax and the form of business
(živnost or s.r.o.) also need an accountant's check.

## What the product needs that it does not have

| Need | Why | Smallest version |
|---|---|---|
| Payments | Sell the passes | Stripe Checkout or a Czech gateway (GoPay, Comgate), with card and bank transfer |
| Access control | Only paid users get the paid layer | A pass code tied to the buyer's email, checked by one serverless function. The rest of the site stays static on GitHub Pages |
| Parent as the account owner | Pupils are 14–15. Under 15, a child's own consent to data processing is not valid in Czechia (zákon 110/2019 Sb.) | The parent buys and owns the account; progress stays on the device; collect no data about the child |
| Entrance-exam content | None exists today; the site starts at SŠ level | About 15 stage chapters for the main task types, plus practice sets |
| Practice tasks | CERMAT tests are copyrighted ("Předmětem autorských práv Cermat") | Write original tasks in CERMAT style; link to CERMAT's own published tests |
| Terms and privacy policy for paid users | Consumer law and GDPR | A lawyer-checked template, once, before the first sale |

## Timeline

| When | Step | Gate to pass |
|---|---|---|
| Dec 2026 – Feb 2027 | Phase 0–1 of [roadmap.md](roadmap.md): honest site, analytics, stage pilot with 5 students | Students can explain the formula after a stage chapter |
| Mar – Apr 2027 | **Demand test for the 2027 entrance exams.** Build 3 free entrance-exam stage chapters, a waitlist and a "předprodej 2028" page at 490 Kč | At least 50 pre-orders or 500 waitlist sign-ups |
| May – Sep 2027 | Build the paid layer: 15 entrance-exam chapters, practice sets, payments, pass codes | Content and payments work end to end |
| Oct 2027 – Apr 2028 | **First real season.** Lane A on sale. Pilot lane C with 3 schools for free | 200+ passes sold; conversion measured |
| May 2028 – Apr 2029 | Second season: lane B, paid lane C, more content | Revenue run rate on the 1.2 million Kč track |

**If the demand test fails** (few pre-orders, few sign-ups), do not build the paid layer.
Keep the site free and look at grants or school licences instead.

## Costs until it pays back

All figures are estimates. Prices of services are approximate and need checking before buying.

### Cash, December 2026 to April 2028 (before the first real season)

| Item | Estimate |
|---|---|
| Domain, 16 months | 300–600 Kč |
| Hosting (GitHub Pages) and one serverless function (free tier) | 0 Kč |
| Analytics (Plausible; Umami's free tier would be 0) | 0–4 000 Kč |
| Email tool as the list grows to thousands | 5 000–15 000 Kč |
| Lawyer: terms, privacy policy, CERMAT copyright question | 10 000–30 000 Kč |
| Accountant and business registration | 5 000–15 000 Kč |
| Rewards for the 5–7 pilot students | 2 000–4 000 Kč |
| Conferences and travel | 2 000–5 000 Kč |
| First ad test (January 2028) | 5 000 Kč |
| **Total** | **about 30 000–80 000 Kč** |

Payment fees (a few percent per sale) start only with the first sale. If the project becomes the
main income instead of a side activity, mandatory OSVČ social and health insurance advances add
several thousand Kč every month. Check the current minimums with the accountant.

### Time, the real cost

| Work | Hours |
|---|---|
| Phase 0–1: honest site, analytics, student pilot | about 60 |
| Demand test: 3 entrance-exam chapters, waitlist, pre-order page | about 60 |
| Paid layer: 15 chapters, practice sets, payments and pass codes | about 400 |
| Growth routine, about 6 hours a week for 70 weeks | about 420 |
| **Total by April 2028** | **about 900–1 000 hours** |

That is 110–125 working days. Valued at 5 000–7 000 Kč per day, that time is worth roughly
550 000–875 000 Kč.

### When it pays back

| Point | Cash | Including your time |
|---|---|---|
| Spring 2027, demand test passes (50 pre-orders × 490 Kč) | About 25 000 Kč in; covers part of the lawyer | Far behind |
| April 2028, first season (200–300 passes) | 200 000–300 000 Kč in; **cash costs paid back** | About 300 000–700 000 Kč still behind |
| 2029, second paid season (target 1.2 million Kč a year) | Profitable | **Time paid back during 2029**, if the targets hold |

If the spring 2027 demand test fails, stop before the paid layer. The loss is then about
10 000–20 000 Kč in cash and about 120 hours.

## Risks

1. **Reach is the real bottleneck, not the product.** 27 000 free users from one cohort is a lot
   for a solo project with no marketing budget. Mitigation: SEO pages for every task type,
   teachers, parent Facebook groups, YouTube shorts of stage beats.
2. **Content production speed.** One person writes all chapters in TypeScript. Mitigation:
   prioritise by search demand; consider AI-assisted drafting with human review.
3. **Seasonality.** Revenue arrives in 4 months; costs and work run all year. Plan cash flow
   around it.
4. **Strong competitors with brands.** Scio, Doctrina and local courses own the entrance-exam
   market. The differentiator must be visible in the first 30 seconds: the stage, not more tests.
5. **The mission conflict.** A paywall can lock out the struggling student the project is for.
   Mitigation: the aha chapters stay free forever; only exam prep is paid.
6. **Time.** If this runs beside a full-time job, the timeline above slips.

## What would make it bigger than 100 000 Kč a month

Not needed for the target, only noted for later:

- Slovakia: same language family, its own entrance and maturita exams. Slovakia plans to bring
  back mandatory maturita math around 2030/31.
- Other entrance-exam subjects (Czech language), which every pupil also sits.
- The "Poradím se s AI" OP JAK call (2026) requires cooperation with at least 5 schools. It is
  a possible grant route once school pilots exist.

## Sources

- [ČTK — 2025 entrance exam: about 124 650 pupils](https://www.ceskenoviny.cz/zpravy/jednotnou-prijimaci-zkousku-bude-letos-konat-zhruba-o-3300-zaku-vice-nez-loni/2658804)
- [Jihlavský deník — prep course prices](https://jihlavsky.denik.cz/zpravy-region/pripravne-kurzy-prijimacky-2027-jihlava-online-prehled-ceny/)
- [Olomoucký deník — prep course prices](https://olomoucky.denik.cz/zpravy-region/pripravne-kurzy-prijimacky-2027-olomouc-online-prehled-ceny/)
- [Scio — online kurz Matematika](https://www.scio.cz/online-kurz-matematika)
- [prijimacizkousky.cz — prep prices](https://prijimacizkousky.cz/priprava/matematika)
- [Doctrina — nanecisto.online](https://nanecisto.online/matematika/)
- [MŠMT — maturita 2025 results](https://msmt.gov.cz/ministerstvo/novinar/vysledky-jarnich-maturit-2025)
- [ČSÚ — schools and pupils 2025/2026](https://csu.gov.cz/materske-zakladni-a-stredni-skoly)
- [Umíme to — school leaflet with pricing](https://www.umimeto.org/asset/global/img/Umime-informacni-letak-v3.pdf)
- [Superprof — tutoring prices](https://www.superprof.cz/lekce/matematika/ceska-republika/)
- [Userpilot — freemium conversion (EdTech 2.6 %)](https://userpilot.com/blog/freemium-saas/)
- [Bolder Apps — freemium app economics 2026](https://www.bolderapps.com/blog-posts/freemium-app-economics-2026)
- [epravo.cz — zákon 110/2019 Sb., consent age 15](https://www.epravo.cz/top/clanky/novy-zakon-o-zpracovani-osobnich-udaju-109312.html)
- [Cermat — maturita math test (copyright notice)](https://maturita.cermat.cz/files/files/MA_2025_TS.pdf)
- [OP JAK — "Poradím se s AI" call](https://opjak.cz/wp-content/uploads/2026/06/Letak_Vyzva_Poradim-se-s-AI.pdf)
- [Deník N — Slovak mandatory maturita math timeline](https://dennikn.sk/minuta/5643744)
