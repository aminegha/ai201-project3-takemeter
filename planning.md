# TakeMeter Planning Document

## Project Overview

For this project, I will build **TakeMeter**, a text classifier that evaluates the type of take being made in NBA online discourse. The goal is not simply to classify comments as "good" or "bad," but to distinguish between different kinds of basketball discussion: reasoned analysis, unsupported hot takes, and emotional reactions.

The chosen community is NBA Reddit / NBA online discussion communities. This community is a good fit because NBA discourse is active, opinion-heavy, and varied in quality. Fans regularly post detailed analysis, bold claims, emotional reactions, jokes, and quick responses to games or player performances. These differences are meaningful to the community because people often distinguish between thoughtful basketball discussion, overconfident takes, and immediate fan reactions.

---

## Community

I chose NBA Reddit / NBA online discourse as the community for this classifier.

This community is a strong fit for a classification task because NBA discussions contain many different types of comments. Some users explain their opinions using statistics, tactical observations, player comparisons, or team context. Other users make bold claims with little support, such as declaring that a player is overrated or that a team should blow up its roster. Many comments are also immediate emotional reactions to a game, highlight, trade, or playoff result.

Because these distinctions are common in sports discourse, the labels are grounded in how NBA fans actually talk about comment quality. A regular participant in NBA discussions would recognize the difference between a thoughtful analysis, a hot take, and a reaction.

---

## Label Taxonomy

This project will use three labels:

1. `analysis`
2. `hot_take`
3. `reaction`

The labels are designed to be mutually exclusive. Each comment should belong to exactly one label based on its main purpose and structure.

---

## Label 1: `analysis`

### Definition

A comment should be labeled `analysis` if it makes a reasoned basketball argument using specific evidence, statistics, tactical observations, historical comparison, or contextual explanation.

The comment does not need to be long, but it should explain why something is happening or support its claim with clear reasoning.

### Clear Examples

Example 1:

> The Nuggets struggle when Jokic sits because their bench units lose spacing and playmaking. Murray can create shots, but without Jokic initiating from the elbow, the offense becomes much easier to guard.

Example 2:

> SGA's scoring jump is not just because of free throws. His midrange efficiency, lower turnover rate, and improved passing out of double teams have made him harder to defend this season.

### Why These Fit

Both examples give a basketball claim and explain the reasoning behind it. They are not just emotional reactions or unsupported opinions.

---

## Label 2: `hot_take`

### Definition

A comment should be labeled `hot_take` if it makes a bold, confident, controversial, or exaggerated basketball claim with little, weak, or cherry-picked support.

The claim might be true or false, but the important feature is that the comment asserts more than it proves.

### Clear Examples

Example 1:

> Tatum is never winning a championship as the best player on a team.

Example 2:

> The Suns are cooked. That core has no future.

### Why These Fit

Both examples make strong claims, but they do not provide enough reasoning or evidence to justify the conclusion.

---

## Label 3: `reaction`

### Definition

A comment should be labeled `reaction` if it mainly expresses emotion, hype, frustration, humor, surprise, or an immediate response to an NBA event.

A reaction comment may have an opinion, but it does not develop that opinion into a broader argument.

### Clear Examples

Example 1:

> ANT IS INSANE 😭😭

Example 2:

> That was the worst final possession I have ever seen.

### Why These Fit

Both examples are mainly emotional responses. They express how the commenter feels in the moment rather than making a developed argument.

---

## Hard Edge Cases

The hardest edge case will likely be the boundary between `analysis` and `hot_take`.

Some NBA comments include one statistic or one piece of evidence, but still feel more like a hot take than actual analysis.

Example:

> LeBron is overrated because his playoff record against top-seeded teams is below .500.

This comment includes a statistic, so it could look like `analysis`. However, the framing is broad and controversial, and the evidence is very limited. Unless the comment explains why that statistic matters, compares it fairly, or gives more context, I would label it `hot_take`.

### Decision Rule: `analysis` vs. `hot_take`

If a comment uses specific evidence as part of a reasoned explanation, I will label it `analysis`.

If a comment uses a statistic or fact mainly as a quick punchline for a bold claim, I will label it `hot_take`.

Another hard edge case is the boundary between `hot_take` and `reaction`.

Example:

> This team is trash.

This could be a `reaction` if it is just emotional frustration after a bad game. But if the comment expands into a broader claim, such as:

> This team is trash and should blow everything up.

then it becomes closer to `hot_take` because it is making a broader confident judgment about the team.

### Decision Rule: `hot_take` vs. `reaction`

If the comment is mainly expressing emotion about a moment, I will label it `reaction`.

If the comment makes a broader confident claim about a player, team, coach, trade, or season, I will label it `hot_take`.

---

## Data Collection Plan

I will collect at least 200 public NBA-related comments or posts.

Possible sources include:

- r/nba game threads
- r/nba post-game threads
- r/nba discussion posts
- Team-specific NBA subreddit comments if needed
- Public NBA discussion posts from other text-heavy platforms if needed

I will collect only public text and will not use private messages, private Discord servers, or content behind authentication.

The dataset will be saved as a single CSV file with at least these columns:

```csv
text,label,notes