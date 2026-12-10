---
name: known-methods
description: Finds the known formulas, statistical methods, and models that already solve a problem in your product, feature, data, or decision, even when you don't know what they are called. Use when you are designing or building something that scores, ranks, compares, forecasts, prices, schedules, or flags things, when you need the name of a method for one problem, or when you want to check that you are not reinventing something. Use when you say "what known methods apply here," "is there a formula for this," "what is this called," "am I reinventing something," "find known methods for this feature," or "what would a statistician do here."
---

# Known Methods

Most problems inside a product (ranking items, measuring agreement, testing a change, forecasting demand, staffing a queue, pricing) were studied years ago in some field. Builders hand-roll them because they don't know the field's name for the problem, so they can't search for it. This skill works backward: from the problem in plain words, to the field's name, to the standard methods, to which one fits the user's data and when it breaks.

## Pick the mode

- **Lookup**: the user has one specific problem ("how do I measure how often my LLM judge agrees with humans"). Skip to Step 3 with that one problem and answer in the reply.
- **Scan**: the user gives a product, feature, spec, repo or dataset and wants to know what applies. Run every step.

If it's unclear, a single question means lookup and anything broader means scan.

## Step 1: Gather inputs

The method depends on the shape of the data more than on the topic. Two raters with yes/no labels need a different method than five raters on a 1-5 scale with missing ratings. So get:

- What the product or feature does, and who uses it
- The data it has or will have. Real sample rows beat a description. Note the type (binary, categories, ordered scale, continuous, counts, time series), how many sources or raters, missing values, skewed classes, and outcomes that haven't happened yet (users who haven't churned)
- The decisions the product or its users make
- Constraints: scale, latency, small samples, whether results must be explainable

If the user points at files, a spec, a repo or a doc, read them instead of asking. In a repo, the database schema, event tracking and any code that computes scores, averages or thresholds tell you the most. Ask only for what would change the answer, in one round at most. If the data doesn't exist yet, keep going and say which picks depend on what it turns out to look like.

## Step 2: Break the product into problems

Walk the product and list every place it does one of these:

- **Measures** a score, rate, quality or agreement
- **Compares** A vs B, before vs after, one segment vs another
- **Ranks** or sorts items, results or people
- **Predicts** demand, churn, time until something happens
- **Decides under uncertainty**: which option to show, when to stop a test, when to alert
- **Allocates** budget, capacity, schedules or matches
- **Prices** or bids
- **Detects** anomalies, fraud, drift, duplicates
- **Aggregates** many people's ratings or votes into one answer

Write each one in plain words and tie it to where it lives in the product. Plain words are the bridge: the user can't search for a method they've never heard of, but they can recognize their own problem.

Mark the spots where the product uses a naive approach today: a raw average, a fixed threshold, eyeballing a dashboard, "pick the winner when it looks good." That's where reinvention hides, and where a known method usually pays off most.

## Step 3: Map each problem to fields and methods

Read `references/pattern-catalog.md`. It maps common product problems to the fields that own them and the named methods. Use it as a checklist to jog recall, not as the full list. For each problem, ask which fields have studied it: statistics, psychometrics, operations research, economics, decision theory, epidemiology, reliability engineering, information retrieval, control theory, ML evaluation, behavioral science. Problems often have their best-known name in a field the user wouldn't think of. Churn is survival analysis from medicine. Sizing a support team is queueing theory from telephone networks.

For each problem, capture:

- The field's name for it, plus 2-3 search terms a specialist would use
- The named methods, what data each needs, and when each breaks
- Which one fits this user's data, and why

Then check the traps section of the catalog (Goodhart's law, Simpson's paradox, regression to the mean, peeking, censoring and others). Flag any that apply to how the product measures or decides things. A known trap the user walks into costs more than a missing method.

## Step 4: Verify before you recommend

Models mix up method variants, invent formulas that look right, and credit the wrong paper, more often for niche methods. For every method you put in the top five, confirm with a web search or a library's docs:

- The method exists under that name
- The formula or core idea you state matches the source
- A maintained implementation exists (name the library and function)

Mark each item **Verified** (you checked a source in this session) or **Unverified**. Never state an unverified formula as fact. If you can't search, say so once and mark everything Unverified.

## Step 5: Rank and cut

A list of 30 methods helps nobody. Rank by:

1. How much it would change a decision, a feature, or a number the user relies on
2. How likely the current naive approach is to be wrong
3. Effort to adopt

Detail the top five. Give the rest one line each. Drop anything that wouldn't change a decision.

## Output

**Lookup mode**: answer in the reply. Give the field's name for the problem, the best method for their data and why, the formula (say what each symbol means) or the library call, when it breaks, one or two alternatives, and the source.

**Scan mode**: the result is something the user will come back to, so save it as a document (the environment's doc type if it has one, otherwise a markdown file) and give the top three findings in the reply. Use this structure:

```
# Known methods for [product or feature]

## Top findings
1. [One line: problem → method → what it changes]
...

## Details
### 1. [Problem in plain words]
- Where it shows up: ...
- Field and search terms: ...
- Methods: [name]: needs ..., breaks when ...
- Pick for this data: ... because ...
- What it changes: ...
- Implementation: [library.function]
- Source: ... (Verified / Unverified)

## Likely reinventions
[Naive approaches in the product today and what replaces each]

## Traps that apply
[Each trap, where it bites, how to check]

## Also worth a look
[One line each]

## Open questions
[What you'd need to know to go further]
```

Write in plain words and define jargon the first time it appears. Keep every line about this product: no textbook sections the user didn't need.

## After the first run

New features bring new data, and new data brings new problems. Suggest running this again on each feature as it gets built, not just once on the whole product.
