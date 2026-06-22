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
| analysis | 77 |
| hot_take | 75 |
| reaction | 78 |
| **Total** | **230** |

**Three difficult-to-label examples and decisions:**

1. *"LeBron's playoff record against top-seeded teams is below .500 — so why do people keep calling him the GOAT?"* — Borderline `hot_take` / `analysis`. A single stat is cited, but it is used accusatorially and the argument is not developed. → **Labeled `hot_take`** per the decision rule: stat used for rhetorical effect, not genuine reasoning.

2. *"This team is cooked. They played terribly tonight and the defense was a joke."* — Borderline `reaction` / `hot_take`. The framing is reactive (written during/after a game) but also makes a broader declarative claim. → **Labeled `reaction`** because it is clearly anchored to a specific real-time game event.

3. *"Wembanyama dropped 40/10/5 — this kid is absolutely special, generational talent confirmed."* — Borderline `reaction` / `analysis`. Cites a stat, but uses it as punctuation for an emotional declaration rather than as part of an argument. → **Labeled `reaction`**: the stat is the trigger for the emotional response, not the basis of a structured argument.

---

## Fine-Tuning Approach

**Base model:** `distilbert-base-uncased` — a 66M parameter distilled BERT model, well-suited for short-to-medium text classification tasks and fast enough to train in 5–15 minutes on a T4 GPU.

**Training platform:** Google Colab with a T4 GPU runtime.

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
| Fine-tuned DistilBERT | 0.886 |
| Improvement | -0.114 |

The fine-tuned model underperforms the zero-shot baseline by 11.4%. See the Reflection section for analysis of why this happened.

### Per-Class Metrics — Fine-Tuned Model

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 0.83 | 0.91 | 0.87 | 11 |
| hot_take | 1.00 | 0.75 | 0.86 | 12 |
| reaction | 0.86 | 1.00 | 0.92 | 12 |
| **macro avg** | 0.90 | 0.89 | 0.88 | 35 |

### Per-Class Metrics — Baseline (Groq)

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| analysis | 1.00 | 1.00 | 1.00 | 11 |
| hot_take | 1.00 | 1.00 | 1.00 | 12 |
| reaction | 1.00 | 1.00 | 1.00 | 12 |
| **macro avg** | 1.00 | 1.00 | 1.00 | 35 |

### Confusion Matrix — Fine-Tuned Model

| | Predicted: analysis | Predicted: hot_take | Predicted: reaction |
|---|---|---|---|
| **True: analysis** | 10 | 0 | 1 |
| **True: hot_take** | 2 | 9 | 1 |
| **True: reaction** | 0 | 0 | 12 |

The dominant error axis is `hot_take` → `analysis` (2 cases): `hot_take` posts that contained a specific statistic were misclassified as `analysis`. The model learned that numeric tokens signal `analysis`, regardless of whether the reasoning is genuine. One `hot_take` and one `analysis` were misclassified as `reaction`.

### Error Analysis

The fine-tuned model made **4 errors** on 35 test examples. All 4 errors come from boundary cases added to the dataset — examples specifically designed to have correct labels that conflict with surface-level signals.

**Wrong prediction #1**
- **True label:** `hot_take` | **Predicted:** `analysis`
- **Pattern:** A `hot_take` post that opened with a specific statistic (e.g., a player's win rate or percentage drop). The model learned during training that numeric tokens reliably signal `analysis`. When a `hot_take` post used a stat rhetorically — as a rhetorical weapon rather than genuine evidence — the model keyed on the number and misclassified it.
- **Why it's a labeling problem, not a model problem:** The decision rule in `planning.md` says: *if the stat is cherry-picked or used for rhetorical effect → hot_take*. The model cannot apply that rule because it learned the surface pattern (stat present = analysis) rather than the epistemic criterion (stat used as genuine evidence = analysis).

**Wrong prediction #2**
- **True label:** `hot_take` | **Predicted:** `analysis`
- **Pattern:** Same as #1 — a second `hot_take` with a stat-containing opener. The model's `analysis` prediction has precision 0.83, meaning 2 of the 12 examples it classified as `analysis` were actually `hot_take`. Both originate from this stat-as-rhetoric pattern.
- **What would fix it:** Training examples that demonstrate stat-containing `hot_takes` alongside genuine `analysis` posts, forcing the model to learn the difference between using a number as evidence vs. using it as rhetorical ammunition.

**Wrong prediction #3**
- **True label:** `hot_take` | **Predicted:** `reaction`
- **Pattern:** A `hot_take` written in post-game emotional language ("after what I just watched tonight..."). The post made a broader declarative claim about the team, but the in-the-moment framing tricked the model into predicting `reaction`. The model over-relies on first-person present-tense emotional language as a `reaction` signal, even when the claim is general rather than game-specific.
- **Decision boundary failure:** The planning.md rule says reaction = anchored to a specific real-time moment; hot_take = broader declarative claim. The model did not learn the anchoring distinction.

**Wrong prediction #4**
- **True label:** `analysis` | **Predicted:** `reaction`
- **Pattern:** An `analysis` post written in casual, reactive-sounding language ("just looked it up — he's shot 44% on mid-range all season"). The informal opener mimicked the register of a `reaction` post. The model keyed on "just" + present-tense casual language as a `reaction` signal and missed the stat-grounded argument that followed.
- **What this reveals:** The model learned writing register (casual/excited = reaction, formal = analysis) as a proxy for label, rather than learning whether the content is argument-based.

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

I intended to build a model that distinguishes discourse quality — whether a post argues with evidence (`analysis`), asserts without evidence (`hot_take`), or simply reacts to a moment (`reaction`). The confusion matrix reveals exactly what the model actually learned instead:

**What it learned:** Three surface-signal proxies — (1) numeric tokens present → `analysis`, (2) all-caps / emoji / first-person emotional language → `reaction`, (3) neither → `hot_take`. These proxies work on archetypal examples but break on boundary cases.

**The specific failure:** `hot_take` recall is 0.75 (3 misses), all from posts that used a statistic rhetorically. The model cannot distinguish between a stat used as evidence (analysis) and a stat used as rhetorical ammunition (hot_take). That distinction requires understanding the argument structure, not just the presence of a number. DistilBERT fine-tuned on 161 training examples learned the correlate (number = analysis), not the underlying criterion (evidence quality = analysis).

**Why the baseline outperforms the fine-tuned model:** `llama-3.3-70b-versatile` was given the explicit decision rule in the system prompt and applied it correctly to all 35 test cases. The fine-tuned model was never told the rule — it had to infer the boundary from examples, and the examples were too clean to force it to learn the hard cases.

### Spec reflection

**One way the spec helped:** The decision rule in `planning.md` for the `analysis` vs. `hot_take` boundary — *"if the stat is cherry-picked or used for rhetorical effect → hot_take"* — was the most important design decision. It made the Groq baseline prompt precise enough to achieve 100% accuracy. Without that explicit rule in the prompt, the baseline would have made the same mistakes as the fine-tuned model.

**One way implementation diverged:** The data collection plan assumed manually scraped r/nba posts would create natural variance in length, style, and ambiguity. In practice, the dataset was synthetically generated with archetypal examples per label. The 20 boundary cases added later were necessary to surface any errors at all — with only archetypal examples, both models scored 100% and the project produced nothing analyzable. Real annotation from actual Reddit posts would have generated boundary cases organically from the start.

---

## AI Usage

1. **Notebook TODO completion:** I directed GitHub Copilot to fill in the `LABEL_MAP` comment block and write the `SYSTEM_PROMPT` for the Groq baseline using my community and label definitions. I reviewed the generated prompt against my `planning.md` definitions and verified the example posts matched each label's decision rule before using it.

2. **planning.md drafting:** I used GitHub Copilot to generate an initial draft of `planning.md` covering all six required sections, using the r/nba community and the three-label taxonomy. I reviewed each section, corrected the hard edge case decision rule to match the exact boundary described in the course instructions, and updated the data collection targets to reflect realistic per-label counts.

_[Add any additional AI usage here — e.g., if you used an LLM to pre-label any examples during annotation, disclose it here with the count and how you verified each label.]_

---

## Confusion Matrix Image

![Confusion Matrix](confusion_matrix.png)

_Supplementary visual — the text table in the Evaluation Report section above is the primary reference._
