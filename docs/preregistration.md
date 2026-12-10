# Pre-registration
Written: 2026-12-09T16:05 (before the full run)
Prompt version: 2fe6b71a1a (frozen after a 5-persona pilot, used only to check the prompt works)
Main model: models/gemini-3.5-flash, temperature 0.7. Cross-check model: Groq openai/gpt-oss-120b.

## Hypotheses
H1: Immediate action or Accountability ranks first most often (crisis research: corrective action and apology work best when the company is to blame).
H2: The blame-shifting control ranks last most often; the empty control ranks fifth. If not, the simulation is not working.
H3: 'Stop using' scores vary little between statements (behaviour is driven by the news of fires, not the statement).

## Primary outcome
Share of personas ranking each statement first (100 personas x 2 rotated orders).
Secondary: mean of trust + reassured + buy_again (1-7).

## Decision rule
Recommend the statement with the highest first-place share IF the 95% bootstrap confidence interval of its lead over the runner-up excludes zero
AND it also wins (a) in both rotated orders and (b) on the second model.
Otherwise report the top two as a tie and recommend combining them.

## Checks
1. Controls (H2). 2. Bootstrap CIs over personas. 3. Position bias across rotations.
4. Shuffled personas (persona details mixed up): if results match real personas, the persona details are not doing anything.
5. Cross-model agreement (Groq). 6. Segments: trust, youngest child under 6, below 200% poverty, degree.

## Amendment (2026-12-09T16:58, before any analysis)
Gemini free quota ran out after a few personas (HTTP 429), so the main model is now openai/gpt-oss-120b and the cross-check is qwen/qwen3.8-27b (different model family), both via Groq. Prompt unchanged (2fe6b71a1a). Check 4 uses a no-persona baseline (generic American adult) instead of shuffled personas. Partial Gemini answers are kept as a small third-model check.
