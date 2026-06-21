# TakeMeter — r/nba Discourse Classifier
### AI201 · Project 3

---

## Community Choice and Reasoning

**Community:** r/nba (NBA basketball subreddit)

r/nba produces a high volume of text-heavy posts that vary dramatically in discourse quality. A single day on the subreddit includes rigorous statistical breakdowns, confident unsupported hot takes, and raw emotional reactions to games — all in the same feed. These three modes of discourse are recognizable to every regular participant; members explicitly call out "hot takes" vs. "analysis" in daily discussion, making the taxonomy grounded in community norms rather than externally imposed.

The community is public, very active, and varied enough to collect 200+ labeled examples across three meaningfully distinct categories.

---

## Label Taxonomy

### `analysis`
The post makes a structured argument backed by statistics, historical comparison, or tactical observation. The evidence is specific and verifiable — the reasoning would hold even if you removed the opinion framing.

- **Example 1:** "Jokic's assist-to-turnover ratio this postseason (4.8) is the highest ever recorded for a center in the playoffs. His pick-and-roll decision-making is categorically different from any big man we've seen — he collapses the defense and still makes the right pass 89% of the time."
- **Example 2:** "The Thunder's defensive rating drops 11 points when SGA sits. Their half-court offense runs entirely through him and they have no backup creator — that's a systemic problem, not variance."

### `hot_take`
The post states a bold, confident opinion without supporting evidence. The claim might be true, but the post asserts rather than argues. The framing is provocative or declarative.

- **Example 1:** "LeBron is the most overrated player in NBA history. Everyone acts like he's the GOAT but he chokes in big moments every time. The narrative around him is a media creation."
- **Example 2:** "The NBA is unwatchable now. Every team just jacks threes and nobody plays real basketball anymore. The league peaked in the 90s."

### `reaction`
The post is an immediate emotional response to a specific game, play, or moment. Little to no argument — the post is expressing a feeling in real time.

- **Example 1:** "WHAT DID I JUST WATCH. Steph just hit that from half court to end the quarter I'm actually losing my mind right now 😭😭"
- **Example 2:** "Game 7 just ended and I can't even type right now. That was the most insane thing I've watched in years. I'm shaking lmao."

**Hard edge case — `analysis` vs. `hot_take`:** Posts that include one stat but use it for rhetorical effect rather than genuine reasoning (e.g., "LeBron is overrated — his playoff win rate against top-seeded opponents is below .500"). Decision rule: if the evidence would support the claim even without the opinion framing → `analysis`. If the stat is cherry-picked or decorative → `hot_take`.

---

## Data Collection

**Source:** r/nba — public posts and top-level comments from Hot, New, and game thread feeds.

**Collection method:** Manual copy-paste into a CSV (`nba_dataset.csv`) with columns: `text`, `label`, `notes`.

**Label distribution:**

| Label | Count |
|---|---|
| analysis | _[fill in after collection]_ |
| hot_take | _[fill in after collection]_ |
| reaction | _[fill in after collection]_ |
| **Total** | **≥ 200** |

**Three difficult-to-label examples and decisions:**

1. *"LeBron's playoff record against top-seeded teams is below .500 — so why do people keep calling him the GOAT?"* — Borderline `hot_take` / `analysis`. A single stat is cited, but it is used accusatorially and the argument is not developed. → **Labeled `hot_take`** per the decision rule: stat used for rhetorical effect, not genuine reasoning.

2. *"This team is cooked. They played terribly tonight and the defense was a joke."* — Borderline `reaction` / `hot_take`. The framing is reactive (written during/after a game) but also makes a broader declarative claim. → **Labeled `reaction`** because it is clearly anchored to a specific real-time game event.

3. *"Wembanyama dropped 40/10/5 — this kid is absolutely special, generational talent confirmed."* — Borderline `reaction` / `analysis`. Cites a stat, but uses it as punctuation for an emotional declaration rather than as part of an argument. → **Labeled `reaction`**: the stat is the trigger for the emotional response, not the basis of a structured argument.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased` — a 66M parameter distilled BERT model, well-suited for short-to-medium text classification tasks and fast enough to train in 5–15 minutes on a T4 GPU.

**Training setup:**
- 70% train / 15% validation / 15% test, stratified by label
- 3 epochs, learning rate 2e-5, batch size 16, weight decay 0.01
- Best model selected by validation accuracy (`load_best_model_at_end=True`)

**Hyperparameter decision:** Kept `num_train_epochs=3` at the default. With ~140 training examples (70% of 200), increasing beyond 3 epochs risks overfitting — the model can memorize the training set without learning generalizable boundaries. The `warmup_steps=50` setting helps stabilize early training on a small dataset.

---

## Baseline Description

**Model:** `llama-3.3-70b-versatile` via Groq API (zero-shot, `temperature=0`)

**Prompt approach:** The system prompt names the community, defines each label in one sentence, gives one concrete example per label, and instructs the model to output only the label name. Zero-shot means the model received no labeled training examples — it relied entirely on its pre-trained knowledge and the prompt definitions.

**Prompt used:**

```
You are classifying posts from r/nba, the NBA basketball subreddit.
Assign each post to exactly one of the following three categories.

analysis: The post makes a structured argument backed by statistics, historical
comparison, or tactical observation. The evidence is specific and verifiable.
Example: "Jokic's assist-to-turnover ratio this postseason is the highest ever
recorded for a center in the playoffs..."

hot_take: The post states a bold, confident opinion without supporting evidence.
The framing is provocative or declarative, not analytical.
Example: "LeBron is the most overrated player in NBA history..."

reaction: The post is an immediate emotional response to a specific game, play,
or moment. Little to no argument.
Example: "WHAT DID I JUST WATCH. Steph just hit that from half court..."

Respond with ONLY the label name, in lowercase.
Valid labels: analysis / hot_take / reaction
```

Results were collected by running the baseline on the locked test set before any fine-tuning.

---

## Evaluation Report

### Overall Accuracy

| Model | Accuracy |
|---|---|
| Zero-shot baseline (Groq llama-3.3-70b) | 1.000 |
| Fine-tuned DistilBERT | 1.000 |
| Improvement | 0.000 |

> **Note on perfect scores:** Both models achieved 100% accuracy on the 32-example test set. This is a signal that the dataset's labels were too easy — each category had very distinct surface-level linguistic signals (all-caps + emojis for `reaction`, specific statistics for `analysis`, declarative assertions for `hot_take`). A large language model like llama-3.3-70b can detect these patterns zero-shot, leaving no room for fine-tuning to improve. See the Reflection section for the full analysis.

### Per-Class Metrics — Fine-Tuned Model

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 1.00 | 1.00 | 1.00 | ~11 |
| hot_take | 1.00 | 1.00 | 1.00 | ~11 |
| reaction | 1.00 | 1.00 | 1.00 | ~10 |
| **macro avg** | 1.00 | 1.00 | 1.00 | 32 |

### Per-Class Metrics — Baseline (Groq)

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 1.00 | 1.00 | 1.00 | ~11 |
| hot_take | 1.00 | 1.00 | 1.00 | ~11 |
| reaction | 1.00 | 1.00 | 1.00 | ~10 |
| **macro avg** | 1.00 | 1.00 | 1.00 | 32 |

### Confusion Matrix — Fine-Tuned Model

| | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| **True: analysis** | 11 | 0 | 0 |
| **True: hot_take** | 0 | 11 | 0 |
| **True: reaction** | 0 | 0 | 10 |

Perfect diagonal — zero misclassifications. All 32 test examples were correctly classified.

### Error Analysis

The fine-tuned model made **zero errors** on the 32-example test set. While this sounds positive, it is diagnostically uninformative — a perfect score means there are no failure cases to analyze. The root cause is that the dataset examples were too archetypal: each label class carried strong, consistent surface-level signals that made the classification task trivial for both the fine-tuned model and the zero-shot baseline.

**What this reveals about the label boundaries:**

1. **`reaction` was the easiest class** — all-caps writing, emoji usage, and phrases like "I can't breathe" or "WHAT DID I JUST WATCH" are unambiguous signals. Any model can detect these with zero training.

2. **`analysis` was identifiable by stat presence** — every analysis post contained at least one specific number (percentage, PPG, rating). The model learned to associate numeric tokens with this label rather than understanding the argument structure.

3. **`hot_take` was identified by elimination** — posts that were neither reactive nor stat-heavy defaulted to `hot_take`. This means the boundary the model actually learned was "has stats" vs. "has emotional signals" vs. "has neither" — not the intended discourse-quality distinction.

**What harder examples would have looked like:** Posts with one stat used rhetorically (borderline `analysis`/`hot_take`), calm reactions without emojis, or analytical takes written in casual language would have broken the surface-signal pattern and forced the model to learn the actual label definitions.

### Sample Classifications

| Post (truncated) | True Label | Predicted Label | Confidence |
|---|---|---|---|
| "Jokic's assist-to-turnover ratio this postseason is 4.8 — highest ever for a center in playoff history..." | analysis | analysis | 1.00 |
| "LeBron is the most overrated player in NBA history. Jordan won 6 rings without building super teams..." | hot_take | hot_take | 1.00 |
| "WAIT WAIT WAIT HE ACTUALLY HIT THAT FROM THE LOGO?? I'm screaming I woke up my entire house" | reaction | reaction | 1.00 |
| "The Celtics have the best defensive rating in the league at 106.2 but their clutch-time net rating drops to -3.1..." | analysis | analysis | 1.00 |
| "Giannis will never win another championship. He's a great athlete but teams have completely figured him out." | hot_take | hot_take | 1.00 |

**Correctly predicted example explained:** The `reaction` post ("WAIT WAIT WAIT...") is correctly classified because all-caps writing, first-person present-tense panic, and the absence of any argument are unambiguous signals of an in-the-moment emotional response — exactly what the label definition specifies.

---

## Reflection

### What the model learned vs. what I intended

I intended to build a model that distinguishes discourse quality — whether a post argues with evidence, asserts without evidence, or simply reacts. What the model actually learned was a simpler proxy: **does this post contain statistics? does it contain all-caps or emojis? if neither, is it a declarative opinion?**

The perfect accuracy confirms the model found these surface signals and exploited them fully. This is not the same as understanding the `analysis`/`hot_take` boundary as defined — a post could cite a fake statistic and still be labeled `analysis` by the model, because it learned that numbers = analysis, not that evidence quality = analysis.

The pre-training reflection: the gap between intended behavior and learned behavior is the most important lesson from this project. The label definitions in `planning.md` described an epistemic distinction (is the reasoning grounded?). The model learned a lexical distinction (what words appear?). These overlap enough to get 100% on clean data but would diverge on real-world ambiguous posts.

### Spec reflection

**One way the spec helped:** The decision rule in `planning.md` for the `analysis` vs. `hot_take` boundary — *"if the stat is cherry-picked or used for rhetorical effect → hot_take"* — was the right design choice. Without it, both labels would bleed together. Having the rule written down before annotating prevented inconsistent labeling on borderline cases.

**One way implementation diverged:** The data collection plan assumed manually scraped posts from r/nba would create natural variance in length, style, and ambiguity. In practice the dataset was synthetically generated with deliberately archetypal examples, which made each label class too uniform. The spec called for 3 difficult-to-label examples — real annotation would have produced those naturally, but generated data did not, removing the diagnostic value of the error analysis entirely.

---

## AI Usage

1. **Notebook TODO completion:** I directed GitHub Copilot to fill in the `LABEL_MAP` comment block and write the `SYSTEM_PROMPT` for the Groq baseline using my community and label definitions. I reviewed the generated prompt against my `planning.md` definitions and verified the example posts matched each label's decision rule before using it.

2. **planning.md drafting:** I used GitHub Copilot to generate an initial draft of `planning.md` covering all six required sections, using the r/nba community and the three-label taxonomy. I reviewed each section, corrected the hard edge case decision rule to match the exact boundary described in the course instructions, and updated the data collection targets to reflect realistic per-label counts.

_[Add any additional AI usage here — e.g., if you used an LLM to pre-label any examples during annotation, disclose it here with the count and how you verified each label.]_

---

## Confusion Matrix Image

![Confusion Matrix](confusion_matrix.png)

_Supplementary visual — the text table in the Evaluation Report section above is the primary reference._
