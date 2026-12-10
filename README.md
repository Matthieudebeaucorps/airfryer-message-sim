# Air fryer crisis: which CEO statement works best?

A persona simulation for the Artificial Societies tech task. A US appliance maker's new air fryer has overheated and caught fire in some homes. The CEO has four candidate statements: Accountability, Transparency, Independent scrutiny (called Independent review in the code) and Immediate action. Which one resonates most with a key stakeholder group?

Everything is in one notebook, `airfryer_message_sim.ipynb`. Every model answer is saved in `results/`, so the whole analysis replays without API keys. This README gives the result, then explains each decision we made and what it costs, so the method can be judged on its own terms.

## Result

**Recommendation: lead with Immediate action, pair it with Independent review, and add an explicit unplug-now instruction.**

| Statement | Ranked first, main model (% of personas, 95% CI) | Mean rank, main model | Ranked first, Qwen | Mean rank, Qwen |
|---|---|---|---|---|
| Immediate action | **83.5%** (76.5–90.5) | 1.26 | **93%** | 1.09 |
| Independent review | 5.5% (1.5–10.0) | 2.78 | 5% | 2.68 |
| Transparency | 5.0% (1.5–9.5) | 2.96 | 0% | 3.34 |
| Accountability | 6.0% (2.0–11.0) | 3.05 | 2% | 2.89 |
| Control: empty ("We take the safety of our customers very seriously.") | 0% | 4.94 | 0% | 5.02 |
| Control: blame (incidents blamed on customers not following the manual) | 0% | 6.00 | 0% | 5.98 |

Mean rank runs from 1 (best) to 6. The first-place shares are the pre-registered primary outcome, from `results/summary.json`; the mean ranks are from notebook sections 8.1 and 8.2.

- **Decisive lead.** Immediate action is 78 points ahead of the runner-up (95% CI 66–88), so the lead is not a sampling accident.
- **Other models agree.** Qwen, a different model family, picks the same winner, with a rank correlation of 0.94 (over only six statements, so indicative). Gemini ranks it first in all 14 of its answers, from 8 personas.
- **Controls behave.** The blame control is ranked last in 100% of answers; the empty control averages fifth.
- **Segments agree.** The winner is first in every pre-registered segment (74–88%).
- **The real contest is for second place.** On the composite rating, the three runners-up score 4.40–4.59 against 5.76 for Immediate action and are nearly tied with each other. Independent review is second by mean rank on both models; on first-place share Accountability is half a persona ahead of it on the main model, which is why the notebook names Accountability as runner-up.
- **Why a pairing.** Immediate action is the only statement that says something is being done today, so it was always likely to win a head-to-head against statements about responsibility, explanation or review. The useful question for the client is what to say alongside it.

**What drives the result:** the content of the messages, not the persona details. A generic adult with no details picks the same winner (91%). The personas show that the answer holds across a realistic mix of parents; they are not the source of the answer.

**How to read this.** The simulation ranks messages by how a language model, conditioned on real demographics, expects this audience to react. It is evidence about relative message strength. It is not a poll, and 84% is not a forecast of how many real parents would agree.

## How to run

Replay is the default (`RUN_API_CALLS = False`): every model answer is read from `results/`, with no keys and no cost.

**Locally** (tested with Python 3.13, pandas 2.3 and pandas 3.1):

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter nbconvert --to notebook --execute airfryer_message_sim.ipynb --output executed.ipynb
```

**In Google Colab:** open the notebook from GitHub (File → Open notebook → GitHub), add a cell at the top with `!git clone <this repository's URL>` and `%cd airfryer-message-sim`, then choose Runtime → Run all. The clone is needed because the notebook reads `data/`, `docs/` and `results/`.

Notes:
- The first run downloads about 1 GB of Census microdata and rebuilds the personas from it. In our replay, the rebuilt `data/personas.jsonl`, `data/qa_marginals.csv` and `results/summary.json` came out byte-for-byte identical to the committed files.
- To collect new answers, add free API keys as Colab Secrets or environment variables (`GeminiKey` from [Google AI Studio](https://aistudio.google.com/apikey), `GroqKey` from [Groq](https://console.groq.com/keys)) and set `RUN_API_CALLS = True`. Saved answers are never requested again.

Models: `openai/gpt-oss-120b` (main) and `qwen/qwen3.8-27b` (cross-check) via Groq; `gemini-3.5-flash` (pilot and partial check) via Google AI Studio. Temperature 0.7. Prompt version `2fe6b71a1a`.

## Repo map

```
airfryer_message_sim.ipynb   the full pipeline: data → personas → study → analysis
data/personas.jsonl          the 100 personas (card text, demographics, segments, source household ID)
data/qa_marginals.csv        sample vs weighted population, per variable
docs/preregistration.md      hypotheses and decision rule, written before the full run
results/<run>/               one JSON per model answer (parsed scores and ranking, plus the raw reply)
results/summary.json         headline numbers written by the notebook
requirements.txt             the packages the notebook installs
```

Runs in `results/`: `pilot`, `main`, `check` (Qwen), `baseline` (no persona), `gemini`, and the exploratory robustness runs `affected`, `repeat1`, `repeat2` and `rotations`.

## Method in brief

1. **Population.** Census [ACS PUMS 2024 1-Year](https://www.census.gov/programs-surveys/acs/microdata/access.html) microdata, filtered to households where the householder, or their spouse or partner, has their own child under 12: 208,351 sample households, representing about 23.9M US households.
2. **Weighting.** Census household weight × the share of households of that size that use an air fryer at least weekly ([EIA RECS 2024, table HC3.4](https://www.eia.gov/consumption/residential/data/2024/hc/pdf/HC3.4_2024.pdf), preliminary).
3. **Sampling.** 100 personas by systematic PPS with implicit stratification on region, parent age, youngest child's age, poverty band and degree. The largest gap between sample and population on any of these is 3.5 points.
4. **Attitude.** 17 of 100 personas get high confidence in big business, matching [Gallup, June 2026](https://news.gallup.com/poll/712436/confidence-institutions-remains-near-time-low.aspx), assigned at random.
5. **Persona cards.** Fixed-template text built from the Census record. No AI-written biography.
6. **Study.** A neutral scenario; the four statements plus two controls, shown blind as A–F in a rotated order; 1–7 ratings on four measures; a full ranking; one sentence on what they would do in the next 24 hours.
7. **Pre-registration.** Hypotheses, primary outcome and decision rule written before the full run (`docs/preregistration.md`), with a dated amendment for the change of model.
8. **Checks.** Controls, a bootstrap over personas, position, a no-persona baseline, a second model family, a manipulation check, segments, and exploratory repeats and an "affected unit" variant.

## Decisions and trade-offs

Each item says what we did, why, and what it costs us.

### Audience: US parents of children under 12 who use an air fryer
- **Why.** They carry the highest stakes (a fire risk in a home with young children), and the behaviour the CEO most needs, unplugging the product, matters most here. They are also fully definable from public microdata: a child's age and relationship to the householder are both in PUMS.
- **Cost.** Regulators, retailers and investors would also be reasonable audiences, but they cannot be built from public microdata in the same way. Results here say nothing about them.

### Data: ACS PUMS for people, EIA RECS for air fryers, Gallup for trust
- **Why.** PUMS is the largest public dataset of real US households with weights, so every persona traces to an actual household (`serialno` in `data/personas.jsonl`) and the sample can be checked against the population. RECS is the official US source on appliance use. Gallup's confidence series is the standard public measure of trust in big business.
- **Cost.** The three sources cannot be joined at the person level. We link RECS to PUMS by household size only, and Gallup not at all (see trust below). RECS 2024 is a preliminary release.

### Weighting by weekly air fryer use
- **What.** Each household's Census weight is multiplied by the RECS share of homes of that size using an air fryer at least weekly: 0.434 (two people), 0.518 (three), 0.564 (four), 0.573 (five or more). Each figure is the "Air fryer" row divided by "All homes" in table HC3.4.
- **Why.** The audience is air fryer users, not all parents. Household size is the only variable both surveys share, so it is the only defensible link.
- **Cost.** It assumes air fryer use does not vary with income, region or age within a household size. RECS measures weekly use, not ownership, so occasional users are under-weighted.

### Sampling: systematic PPS with implicit stratification
- **Why.** With 100 draws, simple random sampling can miss a region or an age group by chance. Sorting by the strata and taking equal steps along the cumulative weight gives each household a chance proportional to its weight and spreads the sample evenly across groups. The check is in `data/qa_marginals.csv`: the largest gap is 3.5 points (degree), and region is within 0.2.
- **Cost.** Only the five sorted variables are controlled; others (state, household size, single parenthood) fall where they fall. 100 personas is small for segment cuts: a single persona is 6 points in the high-trust group.

### Trust: 17% high, assigned at random
- **Why.** Census data has no attitudes, and trust in companies is the trait most likely to change how a CEO statement lands. Assigning it at random, independent of demographics, matches the national figure without inventing a link between trust and race, income or region that we have no data for.
- **Cost.** The trust segment tests the trust sentence on the card, not real high-trust parents. Gallup's 17% is "a great deal or quite a lot" of confidence among all US adults; the card says "a great deal", and parents may differ from adults overall. The manipulation check shows the model barely responds to it (mean trust rating 4.39 vs 4.09).

### Persona cards: a fixed template
- **Why.** Letting a model write each biography adds detail no dataset supports (hobbies, opinions, backstory) and quietly steers the answers. A template keeps every sentence traceable to a Census field. Race and ethnicity are kept for the representativeness check but left off the card, to limit stereotyped answers.
- **Cost.** Cards are short and similar to each other, which is part of why personas move the answers so little (see the baseline).

### Scenario and statements
- **What.** A neutral scenario (fires reported, you own this model) with no mention of a recall, so no statement gets a head start. The client's four statements are tested alongside two controls: a blame-shifting statement that any sensible respondent should rank last, and an empty "we take safety seriously" statement that should rank low.
- **Why.** The controls are how we know the simulation responds to content at all. If the blame statement did not come last, nothing else would be worth reading.
- **Cost.** The prompt asks personas to "judge each one as if it were the only thing the CEO said". That makes the comparison cleaner, but a real CEO would combine messages, which is why we recommend a pairing rather than a single statement.

### Blinding and rotation
- **What.** Statements appear as letters A–F with no labels. Persona *i* sees rotation *i* mod 6, so each order is used by 16–17 personas and each statement appears in each position about equally often.
- **Why.** Labels like "Accountability" invite the model to answer from PR theory instead of reacting to the words. Language models have position preferences, and rotation stops those preferences from favouring one statement.
- **Cost.** Most personas saw one order. The planned second order was stopped by Groq's daily cap after 11 personas, and the six-order test never collected new answers. Rotation balances the position effect across statements but does not remove it from individual answers.

### Measures and scoring
- **What.** Each statement is rated 1–7 on trust, reassurance, "stop using it now" and "buy again". The persona then ranks all six and writes one sentence on what they would do in the next 24 hours.
- **Primary outcome:** share of personas ranking each statement first. It is a forced choice, which mirrors the CEO's decision (pick one statement). Personas with two answers count once.
- **Secondary:** the composite, the mean of trust, reassurance and buy again. "Stop using" is left out of the composite because it measures behaviour, not attitude, and a higher score is not "better" for the brand in the same way.
- **Cost.** First place is winner-takes-all and exaggerates margins, which is why mean rank and the composite are reported next to it.

### Models: gpt-oss-120b main, Qwen cross-check, Gemini partial
- **What.** The pre-registered main model was Gemini, but its free quota ran out after a few personas. Before any analysis, the main model switched to `openai/gpt-oss-120b` on Groq, with `qwen/qwen3.8-27b` as the cross-check, and the pre-registration was amended with a timestamp. The 14 Gemini answers are kept as a small third-model check.
- **Why.** A second model from a different family is the cheapest test of whether the result is one model's quirk. Groq's free tier made 300+ calls possible at no cost. gpt-oss is called with low reasoning effort, which keeps each call within the free token budget.
- **Cost.** Free tiers set the size of the study: a partial Gemini check, one order per persona, no completed six-order test.

### Temperature 0.7, one answer per persona
- **Why.** Fixed in the pre-registration and not tuned. It is a middle setting: low enough for valid JSON and coherent rankings, high enough that two similar personas do not return identical answers.
- **Cost.** It adds noise to every individual answer. The repeats measure how much: within one persona, the composite moves almost as much between repeats (spread 0.27) as personas differ from each other (0.38).

### Confidence intervals: bootstrap over personas
- **What.** Resample the 100 personas with replacement 5,000 times (fixed seed), recompute first-place shares, and take the 2.5th and 97.5th percentiles, for each share and for the winner's lead.
- **Why.** It needs no distributional assumptions, keeps both answers of the same persona together, and answers the question that matters: would another draw of 100 parents give the same winner?
- **Cost.** It does not cover the model's own randomness, because each persona has one answer. So the intervals are too narrow for any single persona; the repeats show the aggregate winner is unaffected.

### Baseline: a generic adult with no persona
- **What.** The same prompt with the card replaced by "You are an American adult. You have an air fryer at home and use it most weeks." The pre-registration planned shuffled personas; the amendment switched to this baseline.
- **What it showed.** The same winner at 91%. That is not a failure of the method; it is the finding. The ranking comes from the message content, and the personas show it survives a realistic mix of parents. It also means this setup should not be used to claim differences between segments.

### Pre-registration and deviations
- **Why.** Writing the hypotheses and decision rule down before the full run is what lets us call this a test rather than a story fitted afterwards. The prompt is hashed and the notebook stops if it changes.
- **Deviations, all recorded:** main model changed (amendment, before analysis); baseline changed from shuffled personas to a generic adult (amendment); one order per persona instead of two (daily cap). As a result, the decision rule's condition "wins in both rotated orders" could not be tested as written. The closest check is by rotation group: Immediate action wins in 5 of 6, and loses only in the rotation that shows it first.
- **Hypotheses.** H1 (Immediate action or Accountability first) is supported. H2 (blame last, empty fifth) is supported. H3 ("stop using" varies little between statements) could not be judged, because that rating turned out not to measure behaviour (below).

### Caching and replay
- **Why.** Every answer is validated (scores 1–7, all six letters ranked once) and saved with its model, temperature, prompt version and raw reply. Nothing is requested twice, so reruns are free, every number traces to a file, and reviewers can replay the whole analysis without keys.
- **Cost.** About 1.6 MB of JSON in the repo, and the 11 second-order answers came from a loop that is not repeated in the notebook (it would only read those 11 files back).

## Confidence checks

| Check | Result |
|---|---|
| Controls | Blame ranked last in 100% of answers; empty control mean rank 4.94 ✅ |
| Bootstrap CI (5,000 resamples of personas) | Lead of 78 points, 95% CI 66–88, excludes zero ✅ |
| Second model family (Qwen 3.8) | Same winner, 93%; Spearman 0.94 over 6 statements ✅ |
| Third model (Gemini, partial) | Immediate action first in all 14 answers from 8 personas ✅ |
| Position | Winner in 5 of 6 rotation groups. A statement shown first gets 4% of first picks; Immediate action is first in 4 of 19 answers in position A vs 94–100% elsewhere ⚠️ |
| No-persona baseline | A generic adult picks the same winner (91%) ⚠️ persona details add little |
| Manipulation check | High-trust personas rate trust only slightly higher (4.39 vs 4.09) ⚠️ |
| Segments | Winner first in every segment (74–88%) ✅ |
| Repeats, exploratory (20 personas × 3 answers) | Winner first in 17, 17 and 15 of 20; 7 of 20 personas switched top pick at least once, never to a control ✅ / ⚠️ individuals are noisy |
| "Your unit is affected", exploratory (20 personas) | Immediate action first rises from 17 to 19 of 20: small, in the expected direction ✅ |
| All six orders, exploratory | Not completed (free daily cap) |

## Questions we expect

**If a generic adult gives the same answer, why build personas at all?**
Because we did not know that in advance, and the only way to find out is to test it. The personas show the result holds across a realistic, weighted mix of parents rather than one imagined "average" respondent, and they make the segment check possible. The honest conclusion is that, for this decision, message content dominates; we say so rather than presenting the personas as the source of the insight.

**Is 84% the share of real parents who would prefer Immediate action?**
No. Language models tend to give the most typical answer every time, and first place is winner-takes-all. Read 84% as "a clear and consistent direction". The ratings give a better sense of distance: 5.76 for Immediate action against 4.40–4.59 for the others.

**Does the position effect undermine the result?**
It weakens the precision of the share, not the winner. Every statement sits in position A about equally often, so the penalty for being shown first dilutes all shares instead of favouring one. Immediate action wins in every position except A. The open question is why the main model avoids picking the first statement; the unfinished six-order test was meant to measure that properly.

**Isn't the model just recognising the textbook crisis-PR answer?**
Possibly, and we cannot rule it out. The system prompt tells the model it is not a PR expert and to answer from the persona's own situation, the statements are unlabelled, and the free text reads like a parent's plan rather than a press release (p001: "I'll stop using the fryer today, contact the retailer about a return, and read the recall notice."). But a model trained on crisis-communication writing may still favour the conventional answer. A small real panel is the only real fix.

**You dropped the "stop using" rating after seeing the data. Isn't that cherry-picking?**
It would be if we had dropped it to protect the winner. Here it went the other way: it was the one result that counted against Immediate action. We kept it in the notebook, printed the evidence (personas who rated "stop using" at 2 or below while writing "I'll stop using the fryer today"), and checked the other models: neither Qwen nor Gemini rates Immediate action lowest on that item. All 311 free-text answers across the main, Qwen and baseline runs say the persona will stop using or unplug the fryer.

**Why assign trust at random instead of modelling who trusts big business?**
Because we have no public data linking trust to the Census variables at this level. Modelling it would mean inventing correlations. Random assignment matches the national share and keeps the trust effect clean to measure, at the cost of realism.

**Why temperature 0.7 and only one answer per persona?**
0.7 was used from the pilot onwards, fixed in the pre-registration and never tuned. One answer per persona was a free-tier constraint. The repeats show the cost: individuals are noisy, the aggregate is not.

**How was the prompt developed? Was it tuned until the result looked right?**
A five-persona pilot only checked that answers were valid and sensible. The prompt was then frozen and hashed (`2fe6b71a1a`), and every saved answer carries that hash.

**Why 100 personas?**
The brief asked for 100. It is enough for a clear winner (the lead's interval is 66–88 points) but thin for segments, which is why segment results are reported as "does the winner hold" rather than as estimates.

**What would you do with more time or budget?**
See the next section.

## Limitations

- **Content drives the result, not the persona.** That makes the ranking robust, but this setup cannot reliably detect real differences between segments.
- **Strong position effect.** Balanced by rotation, but most personas saw only one order, and the six-order test was not completed.
- **The intervals cover personas, not model randomness.** Within-persona noise is large (0.27 vs 0.38 between personas). The overall winner is unaffected.
- **The comparison is not like for like.** Immediate action is the only statement with a concrete action. The study shows it wins; it does not show the others are useless as companions to it.
- **These are model responses, not people.** LLM personas tend to flatten group differences and may echo crisis-PR conventions from training data.
- **The "stop using" rating was not valid** on the main model and is not used.
- **Trust is synthetic** and only loosely matched to Gallup's wording.
- **Free-tier limits.** Gemini's quota ran out after 8 personas, Groq's daily cap stopped the second order after 11 answers and the six-order test before any new answer.
- **Preliminary data.** The EIA figures measure weekly use, not ownership, and are preliminary.
- **Segment shares and the descriptive tables count every answer,** so the 11 personas with two answers weigh slightly more there than in the primary outcome. This is why Accountability shows 5% in the notebook's summary table and 6% in the primary share.

## What we would do next

1. **Finish the six-order test** on the 20-persona subset, to measure the position effect directly rather than balancing it.
2. **Repeat each persona** three to five times and fold model randomness into the intervals.
3. **Test the recommendation itself:** Immediate action alone against Immediate action plus Independent review, and add a version with an explicit unplug-now line.
4. **Give personas something that should matter,** such as whether their unit is affected or a past bad experience with a recall, and check that answers move.
5. **Calibrate against people:** run the same statements on a small real panel of parents, with a plainly worded behaviour question, and compare.

## Data sources

- U.S. Census Bureau, American Community Survey 2024 1-Year Public Use Microdata Sample (public domain)
- U.S. Energy Information Administration, Residential Energy Consumption Survey 2024, table HC3.4, preliminary release (March 2026)
- Gallup, Confidence in Institutions, fieldwork 1–15 June 2026, published 13 July 2026
- CPSC recall notices for [Cosori (2023)](https://www.cpsc.gov/Recalls/2023/Two-Million-COSORI-Air-Fryers-Recalled-by-Atekcity-Due-to-Fire-and-Burn-Hazards) and [Insignia (2024)](https://www.cpsc.gov/Recalls/2024/Best-Buy-Recalls-Insignia-Air-Fryers-and-Air-Fryer-Ovens-Due-to-Fire-Burn-and-Laceration-Hazards) air fryers, used to make the scenario realistic
