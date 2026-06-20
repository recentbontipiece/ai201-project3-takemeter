# TakeMeter — Planning Document
### AI201 · Project 3

---

## Community

**Chosen community:** r/nba (NBA basketball subreddit)

r/nba is a strong fit for a discourse-quality classification task because the community produces an enormous volume of text-heavy posts that vary dramatically in quality. A typical day includes rigorous statistical breakdowns, confident unsupported takes, and raw emotional reactions to games — all in the same feed. These three modes of discourse are recognizable to any regular participant, which makes them good candidates for mutually exclusive labels. The boundary between them is meaningful to the community: members explicitly distinguish "analysis" from "hot takes" in daily discussion, making the taxonomy grounded rather than imposed.

The community is public, very active, and produces enough posts per day to collect 200+ examples without needing a scraper.

---

## Labels

### `analysis` (label 0)
**Definition:** The post makes a structured argument backed by statistics, historical comparison, or tactical observation. The evidence is specific and verifiable — the reasoning would hold even if you removed the opinion framing.

- **Example 1:** "Jokic's assist-to-turnover ratio this postseason (4.8) is the highest ever recorded for a center in the playoffs. His pick-and-roll decision-making is categorically different from any big man we've seen — he collapses the defense and still makes the right pass 89% of the time."
- **Example 2:** "The Thunder's defensive rating drops 11 points when SGA sits — that's not just variance, that's a systemic problem. Their half-court offense runs entirely through him and they have no backup creator."

### `hot_take` (label 1)
**Definition:** The post states a bold, confident opinion without supporting evidence. The claim might be true, but the post asserts rather than argues. The framing is provocative or declarative.

- **Example 1:** "LeBron is the most overrated player in NBA history. Everyone acts like he's the GOAT but he chokes in big moments every time. The narrative around him is a media creation."
- **Example 2:** "The NBA is unwatchable now. Every team just jacks threes and nobody plays real basketball anymore. The league peaked in the 90s and has been dying since."

### `reaction` (label 2)
**Definition:** The post is an immediate emotional response to a specific game, play, or moment. Little to no argument — the post is expressing a feeling in real time, not making a claim about the broader NBA.

- **Example 1:** "WHAT DID I JUST WATCH. Steph just hit that from half court to end the quarter I'm actually losing my mind right now 😭😭"
- **Example 2:** "Game 7 just ended and I can't even type right now. That was the most insane thing I've watched in years. I'm shaking lmao."

---

## Hard Edge Cases

**Primary hard boundary: `analysis` vs. `hot_take`**

The hardest posts to classify are those that include one specific statistic but use it to support a vague, accusatory claim. Example:

> "LeBron is overrated — his playoff win rate against top-seeded opponents is below .500."

The stat is real, but the framing is accusatory and the stat is cherry-picked rather than part of a genuine argument.

**Decision rule:** If the post provides specific, verifiable evidence that would support the claim even if you removed the opinion framing, label it `analysis`. If the evidence is vague, cherry-picked, or decorative — just enough to sound credible but not genuine reasoning — label it `hot_take`. A single stat used for rhetorical effect rather than as part of an argument → `hot_take`.

**Secondary hard boundary: `hot_take` vs. `reaction`**

Some posts react to a game but also make a claim. Example: "This team is cooked, they played terribly tonight."

**Decision rule:** If the post is primarily anchored to a specific real-time moment or game (you can tell it was written during or immediately after), label it `reaction`. If it steps back and makes a broader declarative claim about a team, player, or the NBA in general, label it `hot_take`.

---

## Data Collection Plan

**Source:** Reddit — r/nba (public posts and top-level comments, sorted by Hot and New)

**Collection method:** Manual copy-paste from Reddit into a spreadsheet. Each row: `text`, `label`, `notes` (for difficult cases).

**Target distribution:**
- `analysis`: ~70 examples (35%)
- `hot_take`: ~70 examples (35%)
- `reaction`: ~70 examples (30%)

Total: ~210 examples (10 buffer above the 200 minimum)

**Strategy if a label is underrepresented:**
- `analysis` is hardest to find — search for posts with stat tables, percentages, or "breakdown" in the title.
- `reaction` is easiest to find during game threads. Pull from pinned game thread comments.
- `hot_take` is abundant in daily discussion threads.

**Imbalance threshold:** If any single label exceeds 70% of total examples, stop and collect more from the underrepresented labels before proceeding.

---

## Evaluation Metrics

**Primary metric:** Macro-averaged F1 score

Accuracy alone is insufficient here because the dataset may have slight class imbalance, and accuracy would reward a model that over-predicts the majority class. Macro F1 weights all classes equally — a model that ignores `analysis` would be penalized even if it classifies `hot_take` and `reaction` well.

**Per-class F1** will be reported for each label to identify which boundaries the model learned and which it failed to learn.

**Confusion matrix** will show directional error patterns — specifically whether `analysis` ↔ `hot_take` is the primary failure axis (expected, since that boundary is the hardest to define).

**Baseline:** Zero-shot classification with `llama-3.3-70b-versatile` via Groq, using the same test set. This tells us how much fine-tuning actually helped.

---

## Definition of Success

A classifier is genuinely useful for the r/nba community if it can reliably distinguish `analysis` from `hot_take`, since that boundary is the one the community cares most about.

**Minimum threshold:** Fine-tuned model accuracy > 0.65 on the test set, with no single class F1 below 0.50.

**Strong performance:** Macro F1 ≥ 0.70 across all three labels.

**Failure signal:** If fine-tuned model performs at or below the Groq zero-shot baseline, that indicates a labeling or data quality problem worth investigating before submission.

---

## AI Tool Plan

### Label stress-testing
Before annotating 200 examples, I will give Claude the three label definitions and the `analysis` vs. `hot_take` edge case rule, and ask it to generate 8–10 posts that sit on the boundary between those two labels. If I cannot cleanly classify the generated examples, the definitions need tightening.

### Annotation assistance
I will not use an LLM to pre-label the full dataset, as that would defeat the purpose of the exercise. However, for the ~15 most difficult cases identified during annotation, I will ask Claude to apply the decision rules and then verify or override its judgment. Any pre-labeled examples will be disclosed in the AI usage section of the README.

### Failure analysis
After running Section 4 of the notebook, I will paste the wrong predictions printed by the notebook into Claude and ask it to identify common themes (e.g., short posts, use of sarcasm, ambiguous label pair). I will then verify the patterns myself against the raw examples before writing them into the evaluation report.
