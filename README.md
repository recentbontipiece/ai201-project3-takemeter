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
| Zero-shot baseline (Groq llama-3.3-70b) | _[fill in after running notebook]_ |
| Fine-tuned DistilBERT | _[fill in after running notebook]_ |
| Improvement | _[fill in after running notebook]_ |

### Per-Class Metrics — Fine-Tuned Model

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | _ | _ | _ | _ |
| hot_take | _ | _ | _ | _ |
| reaction | _ | _ | _ | _ |
| **macro avg** | _ | _ | _ | _ |

### Per-Class Metrics — Baseline (Groq)

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | _ | _ | _ | _ |
| hot_take | _ | _ | _ | _ |
| reaction | _ | _ | _ | _ |
| **macro avg** | _ | _ | _ | _ |

### Confusion Matrix — Fine-Tuned Model

_Replace the table below with actual values after running Section 4._

| | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| **True: analysis** | _ | _ | _ |
| **True: hot_take** | _ | _ | _ |
| **True: reaction** | _ | _ | _ |

### Error Analysis — 3 Wrong Predictions

_Fill in after running Section 4. Pick the 3 most instructive errors from the printed output._

**Wrong prediction #1**
- **Text:** _[paste text here]_
- **True label:** _[label]_ | **Predicted:** _[label]_ | **Confidence:** _[x.xx]_
- **Analysis:** _[Why did the model fail here? Was it ambiguous language, a post that straddles two labels, or a genuine annotation error?]_

**Wrong prediction #2**
- **Text:** _[paste text here]_
- **True label:** _[label]_ | **Predicted:** _[label]_ | **Confidence:** _[x.xx]_
- **Analysis:** _[analysis]_

**Wrong prediction #3**
- **Text:** _[paste text here]_
- **True label:** _[label]_ | **Predicted:** _[label]_ | **Confidence:** _[x.xx]_
- **Analysis:** _[analysis]_

### Sample Classifications

_Fill in after running Section 4. Run 3–5 posts through the model and record predictions._

| Post (truncated) | True Label | Predicted Label | Confidence |
|---|---|---|---|
| _[post text]_ | analysis | analysis | _[x.xx]_ |
| _[post text]_ | hot_take | hot_take | _[x.xx]_ |
| _[post text]_ | reaction | reaction | _[x.xx]_ |
| _[post text]_ | analysis | hot_take | _[x.xx]_ |

**Correctly predicted example explained:** _[Pick one correct prediction and explain in one sentence why the model's classification is reasonable given the post's content.]_

---

## Reflection

### What the model learned vs. what I intended

_Fill in after running Section 4, guided by the confusion matrix._

Expected: the model would struggle most at the `analysis` ↔ `hot_take` boundary, since both involve making claims about players or teams. `reaction` should be easiest — its linguistic signals (all-caps, emojis, real-time phrasing) are visually distinct.

_[After running: describe what the confusion matrix actually shows. Did the model overfit to surface features like emojis for reaction? Did it learn the analysis/hot_take boundary, or mostly predict one of them?]_

### Spec reflection

_[One way the planning.md helped guide implementation — e.g., the decision rule for the analysis/hot_take boundary prevented ambiguous annotations.]_

_[One way implementation diverged from the spec — e.g., the data collection plan assumed equal class distribution but reaction examples were far easier to find during game threads, creating imbalance that required targeted collection.]_

---

## AI Usage

1. **Notebook TODO completion:** I directed GitHub Copilot to fill in the `LABEL_MAP` comment block and write the `SYSTEM_PROMPT` for the Groq baseline using my community and label definitions. I reviewed the generated prompt against my `planning.md` definitions and verified the example posts matched each label's decision rule before using it.

2. **planning.md drafting:** I used GitHub Copilot to generate an initial draft of `planning.md` covering all six required sections, using the r/nba community and the three-label taxonomy. I reviewed each section, corrected the hard edge case decision rule to match the exact boundary described in the course instructions, and updated the data collection targets to reflect realistic per-label counts.

_[Add any additional AI usage here — e.g., if you used an LLM to pre-label any examples during annotation, disclose it here with the count and how you verified each label.]_

---

## Confusion Matrix Image

![Confusion Matrix](confusion_matrix.png)

_Supplementary visual — the text table in the Evaluation Report section above is the primary reference._
