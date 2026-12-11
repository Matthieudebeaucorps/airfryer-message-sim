# Air fryer crisis: which CEO statement works best?

## The problem

A US appliance maker's new air fryer has overheated and caught fire in some homes. The CEO has to make a public statement, and wants to know which of four options will land best with a key audience. I chose US parents of children under 12 who use an air fryer at home: a fire risk matters most in a home with young children, and this group can be built entirely from public data.

The four options the CEO is choosing between:

1. **Accountability:** "People trusted us to make a safe product. We fell short, and I take responsibility for how we respond and make this right."
2. **Transparency:** "We'll explain what we knew and when, how we're determining which units may be affected, and what we're still investigating."
3. **Independent scrutiny** (called Independent review in the code): "We'll commission an independent review of the incident and our response, and we'll publish its findings."
4. **Immediate action:** "We're recalling the affected units and halting shipments today. We're also checking whether other models are affected."

## How I tested them

I built 100 personas from real Census households, weighted to reflect air fryer users. Each persona reads a neutral scenario (some units caught fire, and you own one), then sees six statements unlabelled as A–F, and ranks them. The main model is gpt-oss-120b, run on Groq.

Two of the six statements are controls I wrote to check accuracy:

- **Blame:** "Our investigation so far shows that most incidents involved customers not following the instructions in the user manual." This tests whether the simulation can spot a bad message. Anyone should reject a CEO blaming the customers, so a working simulation should rank it last.
- **Empty:** "We take the safety of our customers very seriously." This tests whether the simulation separates real content from a platitude, so it should rank low.

Both came out as expected. The blame control is ranked last in all 111 main-run answers, and the empty control is ranked fifth in 105 of them (mean rank 4.94 out of 6).

## The answer

**Lead with Immediate action, paired with Independent review.** Immediate action is ranked first by 83.5% of personas (95% CI 76.5–90.5%), 77.6 points ahead of the runner-up (95% CI 66.5–87.5). The three other statements are nearly tied, each ranked first by 5–6%.

| Statement | Ranked first (% of personas) | Mean rank (1 = best) |
|---|---|---|
| Immediate action | **83.5%** (95% CI 76.5–90.5) | 1.26 |
| Accountability | 6.0% (2.0–11.0) | 3.05 |
| Independent review | 5.5% (1.5–10.0) | 2.78 |
| Transparency | 5.0% (1.5–9.5) | 2.96 |
| Control: empty | 0% | 4.94 |
| Control: blame | 0% | 6.00 |

Immediate action is the only statement that says something is being done today, so it was always likely to win. Independent review is second by mean rank on both the main model and Qwen, so I tried to pair the two as an alternative to a single statement (although Immediate action alone is a clear winner). 

## Other models

I reran the study with two other models, as a cross-check on whether the result is a quirk of gpt-oss-120b.

| Model | Personas | Answers | Immediate action ranked first |
|---|---|---|---|
| gpt-oss-120b (main) | 100 | 111 | 83.5% |
| Qwen 3.8 27B | 100 | 100 | 93% |
| Gemini 3.5 Flash | 8 | 14 | 14 of 14 answers |

- **Qwen** is from a different model family, and it covered all 100 personas. It agrees on the winner and on the order of the six statements (Spearman rank correlation 0.94). With only six statements, that correlation is indicative only. 
- **Gemini** was the planned main model. Its free quota ran out after 8 personas, and the switch to gpt-oss-120b was recorded in the pre-registration before any analysis. I kept its 14 answers as a small third check. Every one of them ranks Immediate action first as well, but I should disregard this check in a real world analysis as it is not accurate. 

Reasoning (extra): I used the free API tiers from Google AI and its free quota ran out. I wanted a cross-check to ask whether a different model saw the same pattern, and Qwen already answered that with all 100 personas. Gemini adds a third family agreeing, but 14 answers are too few to estimate anything precisely, kept them in to show the steps of the work however. 

So the other model(s) confirm the direction, not the size of the lead, and they wouldn't catch a bias all three share, such as echoing crisis-PR conventions from their training data.

## How I checked

- **Pre-registration.** Hypotheses, the main outcome and the decision rule were written down before the full run (`docs/preregistration.md`), and the prompt was frozen after a five-persona pilot.
- **Controls.** Both behaved as expected (see above).
- **Bootstrap CI.** Resampling the 100 personas 5,000 times, the winner's lead over the runner-up has a 95% CI of 66.5–87.5 points, which excludes zero.
- **Position by slot.** The statement shown first is rarely picked: slot A gives 4% of first picks, against about 17% if there were no effect. Immediate action wins 4 of 19 answers when shown in slot A, against 94–100% in every other slot. Rotation balances this across statements, but it is a real effect (see Limitations).
- **No-persona baseline.** The same prompt with a generic adult instead of a persona picks Immediate action 91% of the time.
- **Other models.** Qwen and Gemini agree on the winner, although Gemini's results should be considered with a grain of salt (above).
- **Repeats.** The same 20 personas answered the same prompt three times. Immediate action was ranked first in 17, 17 and 15 of the 20 answers. 7 of 20 personas changed their top pick at least once, never to a control.
- **Decision rule.** Two of the three pre-registered conditions are met: the lead's CI excludes zero, and Qwen picks the same winner. "Wins in both rotated orders" couldn't be tested as written, because only 11 personas got a second order before the free cap. Across the six rotation groups, Immediate action wins 5 of 6; the one it loses is rotation 3, which shows it in slot A.
- **Unit known to be affected.** Told their unit's model number matches the recall, Immediate action first rises from 17 to 19 of the same 20 personas (exploratory).
- **All six orders.** Groq's free daily cap stopped this run before it collected any new answer. The one file in `results/rotations/` is p001's main-run answer, copied in, so the run isn't reported.
- **Sample vs population.** The 100 personas match the weighted population on region, age, youngest child's age, poverty band and degree, with a largest gap of 3.5 points (`data/qa_marginals.csv`).

## Limitations

- **The baseline limitation: personas add little to which statement wins.** A generic adult with no persona details picks Immediate action 91% of the time, close to the 83.5% from the personas. So the ranking is driven mainly by what the statements say, not by who is reading them. The personas still do two useful jobs: they show the result holds across a realistic, representative mix of parents, and they let me look at segments. Immediate action is first in every segment I checked (74–88%), lowest among the 17 high-trust personas at 74%. But because the persona details barely move the answers, the setup can't yet show real differences between segments, and those splits should be read as indicative only.
- **The "stop using" rating was not used.** Immediate action scored lowest (2.11/7), but all 311 free-text answers (main, Qwen and baseline runs) say they'd stop using or unplug the fryer, so the model likely misread the item. This was decided after seeing the data; the ranking, the pre-registered main outcome, is unaffected.
- **Strong position effect.** Most personas saw only one order, and the planned test of all six orders didn't finish because of the free daily cap.
- **The CIs cover variation between personas, not the model's own randomness.** Each persona has one answer. Within one persona, scores move almost as much between repeats (spread 0.27) as personas differ from each other (0.38).
- **The comparison isn't like for like.** Immediate action is the only statement with a concrete action, which is why I recommend it paired with Independent review.

## With more time

These could be explored:

- Finish the six-order test to measure the position effect directly, and repeat each persona a few times to put model randomness into the intervals.
- Test with stronger LLM models and a wider selection of them.
- Test whether "any action" wins by default. Immediate action is the only statement that names a concrete step, so it may win simply for that. Next, add decoy statements that name a concrete but poor action (for example, "We're sending affected customers a discount code today" or "We're updating the user manual this week"). If the decoys also rank high, the model favours any action; if they rank low, it is judging what the action actually does.

## How to run

By default the notebook replays the saved model answers in `results/`, with no API keys and no cost. Run it from the root of the repo:

```bash
pip install -r requirements.txt jupyter
jupyter nbconvert --to notebook --execute airfryer_message_sim.ipynb --output executed.ipynb
```

In Colab, clone the repo in a first cell so the notebook can find `data/`, `docs/` and `results/`.

## Repo map

```
airfryer_message_sim.ipynb   full pipeline: data, personas, study, analysis
data/                        the 100 personas and the sample vs population check
docs/preregistration.md      hypotheses and decision rule, written before the run
results/                     one JSON per model answer, plus summary.json (headline numbers)
requirements.txt             packages the notebook installs
```

**Where the data comes from:** Census [ACS PUMS 2024](https://www.census.gov/programs-surveys/acs/microdata/access.html) households, weighted by weekly air fryer use from [EIA RECS 2024](https://www.eia.gov/consumption/residential/data/2024/hc/pdf/HC3.4_2024.pdf). 17% of personas get high confidence in big business, matching [Gallup](https://news.gallup.com/poll/712436/confidence-institutions-remains-near-time-low.aspx), assigned at random.
