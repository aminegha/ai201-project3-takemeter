# TakeMeter: NBA Discourse Classifier

## Project Overview

TakeMeter is a fine-tuned text classifier that evaluates the type of take being made in NBA online discourse. The goal is not to classify comments as simply "good" or "bad," but to distinguish between different kinds of community discussion: reasoned basketball analysis, unsupported hot takes, and immediate reactions.

For this project, I focused on NBA Reddit / NBA online discussion communities. NBA discourse is a good fit for this task because fans regularly post detailed analysis, emotional reactions, player rankings, legacy debates, and exaggerated claims. These distinctions matter in the community because people often separate thoughtful basketball discussion from reactionary or unsupported takes.

## Community Choice

The chosen community is NBA Reddit / NBA-related public discussion spaces, including threads from communities such as r/nba, r/NBATalk, r/NYKnicks, and similar NBA discussion threads.

I chose this community because it has active, text-heavy discussion with a wide range of discourse quality. Some comments use statistics, matchup details, and roster context. Others are bold claims about player rankings or legacy. Many are emotional fan reactions to games, highlights, or controversial posts. This variety makes the community useful for a classification task.

## Label Taxonomy

The classifier uses three mutually exclusive labels:

| Label | Definition |
|---|---|
| `analysis` | A comment that makes a reasoned basketball argument using specific evidence, statistics, tactical observations, historical comparison, or contextual explanation. |
| `hot_take` | A comment that makes a bold, confident, controversial, or exaggerated basketball claim with little, weak, or cherry-picked support. |
| `reaction` | A comment that mainly expresses emotion, hype, frustration, humor, surprise, sarcasm, or an immediate response, with little to no developed argument. |

### Label Examples

#### `analysis`

Example 1:

> The Knicks were able to punish the Spurs' help defense because KAT pulled Wemby away from the rim, which opened driving lanes for Brunson.

Example 2:

> LeBron has won 41 playoff series and lost 14. Jordan has won 37 and lost 7. I can understand taking Jordan first, but LeBron is clearly above Steph and Kobe in the playoffs.

These are `analysis` because they explain a basketball point using specific evidence, context, or reasoning.

#### `hot_take`

Example 1:

> Brunson is top 5 in the league and anyone who disagrees is lying.

Example 2:

> Curry is not top 10 all time and is overrated.

These are `hot_take` because they make broad or controversial claims without enough supporting reasoning.

#### `reaction`

Example 1:

> LET'S FUCKING GO.

Example 2:

> That dunk took my breath away. What a lob and finish.

These are `reaction` because they mainly express emotion or immediate response rather than developed argument.

## Hard Edge Cases

The hardest boundary was between `analysis` and `hot_take`.

Some comments include one statistic or one piece of evidence but still mainly use it to support a broad claim. For example:

> LeBron has the 2nd most Finals MVPs. Two bus riders could never be better.

This includes evidence, but the comment mainly uses the evidence as a punchline for a broad claim. I labeled this type of comment as `hot_take`.

Another difficult boundary was between `hot_take` and `reaction`.

For example:

> Id take Lamelo rn

This is a short player preference. It is not really emotional like a reaction, but it also does not provide enough support to count as analysis. I labeled this as `hot_take`.

A third difficult case was sarcastic basketball criticism:

> We don't need to put so much on Brunson, he's only shooting 33%. Wet streets cause rain.

This uses a statistic, but the main function is sarcastic criticism of weak statistical reasoning. I labeled this as `hot_take` because it makes a point through sarcasm rather than a fully developed argument.

## Dataset

I collected and labeled 252 public NBA-related comments from Reddit-style NBA discussion threads. The comments came from public threads about player rankings, playoff performance, team strategy, post-game reactions, and legacy debates.

The dataset is stored in:

```text
nba_comments_labeled.csv
```

The CSV has three columns:

```text
text,label,notes
```

- `text`: the comment text
- `label`: one of `analysis`, `hot_take`, or `reaction`
- `notes`: optional notes for difficult cases

### Label Distribution

| Label | Count |
|---|---:|
| analysis | 96 |
| reaction | 95 |
| hot_take | 61 |
| **Total** | **252** |

No label is above 70% of the dataset, so the dataset is not dominated by one class. The smallest class is `hot_take`, which became important later because both models struggled with it.

## Labeling Process

I manually reviewed each comment and assigned one label based on the definitions in `planning.md`.

The main decision rules were:

- If the comment used evidence as part of a reasoned explanation, I labeled it `analysis`.
- If the comment made a broad confident claim without enough support, I labeled it `hot_take`.
- If the comment was mostly emotional, funny, sarcastic, or immediate, I labeled it `reaction`.

AI assistance was used to help format and pre-label batches of pasted Reddit comments, but I reviewed the labels and kept notes for ambiguous examples.

## Model and Training Approach

The fine-tuned model was:

```text
distilbert-base-uncased
```

I used the provided TakeMeter starter Colab notebook. The notebook split the dataset into train, validation, and test sets:

| Split | Count |
|---|---:|
| Train | 176 |
| Validation | 38 |
| Test | 38 |

The main training setup used the notebook defaults:

| Hyperparameter | Value |
|---|---|
| Base model | `distilbert-base-uncased` |
| Epochs | 3 |
| Learning rate | 2e-5 |
| Batch size | 16 |

I kept the default hyperparameters because the dataset was small and the goal was to evaluate whether a standard fine-tuning pipeline could learn the label distinctions without overcomplicating the setup.

## Baseline Model

The baseline was a zero-shot classifier using Groq with `llama-3.3-70b-versatile`.

The prompt defined the three labels, gave one example for each label, and instructed the model to output only one of:

```text
analysis
hot_take
reaction
```

The baseline was evaluated on the same 38-example test set as the fine-tuned model.

## Evaluation Results

### Overall Accuracy

| Model | Accuracy |
|---|---:|
| Groq zero-shot baseline | 0.579 |
| Fine-tuned DistilBERT | 0.447 |

The fine-tuned model performed worse than the zero-shot Groq baseline by 0.132 accuracy points.

### Baseline Per-Class Metrics

| Label | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| analysis | 0.75 | 0.60 | 0.67 | 15 |
| hot_take | 0.17 | 0.11 | 0.13 | 9 |
| reaction | 0.60 | 0.86 | 0.71 | 14 |
| **accuracy** |  |  | **0.58** | 38 |
| **macro avg** | 0.51 | 0.52 | 0.50 | 38 |
| **weighted avg** | 0.56 | 0.58 | 0.55 | 38 |

### Fine-Tuned DistilBERT Per-Class Metrics

| Label | Precision | Recall | F1 | Support |
|---|---:|---:|---:|---:|
| analysis | 0.43 | 1.00 | 0.60 | 15 |
| hot_take | 0.00 | 0.00 | 0.00 | 9 |
| reaction | 0.67 | 0.14 | 0.24 | 14 |
| **accuracy** |  |  | **0.45** | 38 |
| **macro avg** | 0.37 | 0.38 | 0.28 | 38 |
| **weighted avg** | 0.41 | 0.45 | 0.32 | 38 |

### Fine-Tuned Confusion Matrix

Rows are true labels. Columns are predicted labels.

| True \ Predicted | analysis | hot_take | reaction |
|---|---:|---:|---:|
| analysis | 15 | 0 | 0 |
| hot_take | 8 | 0 | 1 |
| reaction | 12 | 0 | 2 |

The fine-tuned model learned to identify many comments as `analysis`, but it almost completely failed to predict `hot_take`. It predicted no test examples as `hot_take`, which gave that class an F1 score of 0.00.

## Error Analysis

### Error 1

Text:

> Lebron without Dwayne wade and Chris Bosh = two less championships. Lebron without Kyrie and Kevin love = one less championship. Lebron without Anthony Davis = one less championship

True label: `hot_take`  
Predicted label: `analysis`

This was labeled `hot_take` because it uses teammate names to make a broad legacy argument against LeBron without deeper context. The model likely predicted `analysis` because the comment has a structured format and mentions specific players, which may look like evidence.

### Error 2

Text:

> Gotta respect the story, salary cut and the outcome. Probably the best PG in the league currently. Hurts to say but I can’t hate the player and his team.

True label: `hot_take`  
Predicted label: `analysis`

This is a `hot_take` because "probably the best PG in the league currently" is a broad ranking claim without enough support. The model likely saw the first sentence about story, salary cut, and outcome as contextual reasoning and over-classified it as `analysis`.

### Error 3

Text:

> Lamelo gotta sleep on his back so his brain doesnt leak out at night

True label: `reaction`  
Predicted label: `analysis`

This is clearly a joke/reaction. The model predicted `analysis`, which suggests it did not reliably learn informal humor or insult-style Reddit language. This may be because the dataset is small and the model overfit to surface cues instead of discourse function.

### Error 4

Text:

> Absolute best defender in the league is debatable but he was without a doubt the best perimeter defender for a time.

True label: `hot_take`  
Predicted label: `analysis`

This was labeled `hot_take` because it makes a strong ranking claim without evidence. The model likely predicted `analysis` because the wording is more balanced than an obvious hot take, especially with the phrase "is debatable."

## Error Pattern Analysis

The main error pattern is that the fine-tuned model over-predicted `analysis`.

The confusion matrix shows:

- All 15 true `analysis` examples were predicted correctly.
- 8 of 9 true `hot_take` examples were predicted as `analysis`.
- 12 of 14 true `reaction` examples were predicted as `analysis`.
- The model predicted zero examples as `hot_take`.

This means the model learned a broad version of `analysis` that included many comments with player names, basketball terms, or structured claims. It did not learn the more subtle difference between a comment that uses evidence well and a comment that only sounds argumentative.

The most difficult label was `hot_take`. This makes sense because `hot_take` is defined partly by the absence or weakness of support. That is a harder signal for a small fine-tuned model to learn than obvious emotional language or explicit statistics.

## Sample Classifications

| Example Comment | Predicted Label | Confidence | Notes |
|---|---|---:|---|
| "LeBron has won 41 playoff series and lost 14..." | analysis | ~0.45 | Reasonable because the comment uses statistics and comparison. |
| "Id take Lamelo rn" | reaction | ~0.36 | Incorrect; this should be `hot_take` because it is a short unsupported player preference. |
| "That dunk took my breath away... What a lob and finish." | analysis | ~0.37 | Incorrect; this is an emotional game reaction. |
| "Lebron without Dwayne Wade and Chris Bosh = two less championships..." | analysis | ~0.47 | Incorrect; the structure looked analytical, but the argument was cherry-picked. |

## Reflection: What the Model Learned vs. What I Intended

I intended the model to learn the difference between reasoned analysis, unsupported hot takes, and emotional reactions.

The fine-tuned model partially learned the language of `analysis`, but it did not learn the boundary between `analysis` and `hot_take`. It seemed to treat many basketball-specific claims as analysis simply because they mentioned players, stats, rankings, or comparisons. This is different from the intended definition, where evidence has to be used in a reasoned way.

The model also struggled with short jokes and sarcastic reactions. Some reaction comments were predicted as `analysis`, probably because DistilBERT had too few examples to learn the informal style of NBA Reddit humor.

Overall, the zero-shot Groq baseline performed better because a larger instruction-following model could use the label definitions directly. The fine-tuned DistilBERT model likely needed more data, better balance for `hot_take`, and more explicitly annotated examples near the `analysis`/`hot_take` boundary.

## Spec Reflection

The planning spec helped by forcing me to define the labels before collecting data. This made annotation more consistent because I had decision rules for ambiguous cases, especially comments that included one statistic but were still mostly hot takes.

The implementation diverged from the original expectation because I expected fine-tuning to improve over the zero-shot baseline. Instead, the fine-tuned model performed worse. This changed the evaluation focus: rather than presenting fine-tuning as a success, the final report focuses on diagnosing why the model failed, especially its inability to learn `hot_take`.

## AI Usage

I used AI assistance in several parts of the project.

First, I used AI to help stress-test and refine the label taxonomy. The main contribution was identifying hard boundaries such as `analysis` vs. `hot_take`, especially when a comment includes one statistic but still uses it as a cherry-picked punchline.

Second, I used AI to help extract comments from messy Reddit copy-paste text and convert them into CSV-ready rows. The AI suggested preliminary labels and notes, but I reviewed the label definitions and accepted or adjusted labels based on the project rules.

Third, I used AI to help analyze the model's wrong predictions. The main pattern identified was that the fine-tuned model over-predicted `analysis` and failed to learn `hot_take`. I verified this pattern using the confusion matrix and the wrong-prediction examples from the notebook.

## Files in This Repository

```text
planning.md
nba_comments_labeled.csv
evaluation_results.json
confusion_matrix.png
README.md
```

## Demo Video

Demo video link: https://drive.google.com/file/d/19uDDDUBcgr1NXC6C0863G2azL9D5wfR1/view?usp=sharing

In the demo, I will show:

1. The fine-tuned model classifying 3–5 NBA comments.
2. One correct prediction and why it is reasonable.
3. One incorrect prediction and why it failed.
4. The evaluation report, including the baseline comparison and confusion matrix.