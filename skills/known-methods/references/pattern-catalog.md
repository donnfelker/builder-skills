# Pattern Catalog

A starting map from common product problems to the fields that study them and their named methods. It jogs recall; it is not complete. Verify any method before recommending it (SKILL.md, Step 4). Library names are starting points to check, not guarantees.

## Contents
1. Measuring
2. Ranking and aggregating ratings
3. Comparing and testing changes
4. Deciding under uncertainty
5. Predicting
6. Capacity, queues and allocation
7. Pricing, credit and markets
8. Detecting
9. Text, search and similarity
10. Reliability and operations
11. Traps and mental models

---

## 1. Measuring

**How much raters or judges agree (humans, LLM judges, labelers).** Field: inter-rater reliability.
- Cohen's kappa: 2 raters, categories
- Weighted kappa: 2 raters, ordered scale (1-5)
- Fleiss' kappa: 3+ raters, categories
- Krippendorff's alpha: any number of raters, missing ratings, any scale
- Gwet's AC1: when one class dominates and kappa reads too low (the "kappa paradox")
- Intraclass correlation (ICC): continuous scores
- Libraries: statsmodels.stats.inter_rater, R `irr`, Python `krippendorff`, pingouin.intraclass_corr

**Whether a quiz, survey or assessment measures consistently, and how hard each question is.** Field: psychometrics.
- Cronbach's alpha, McDonald's omega: internal consistency
- Item response theory (Rasch, 2PL, 3PL): question difficulty and test-taker ability on one scale

**Skill or quality ratings from head-to-head results.** Field: paired comparison models.
- Elo, Glicko-2 (adds rating uncertainty), TrueSkill (teams), Bradley-Terry (used in LLM arena leaderboards)

**A rate from a small number of events (3 signups from 10 visitors).** Field: interval estimation for proportions.
- Wilson score interval, Agresti-Coull, Bayesian beta-binomial
- Library: statsmodels proportion_confint(method="wilson")

**Whether predicted probabilities can be trusted.** Field: forecast calibration.
- Brier score, log loss, reliability diagrams, expected calibration error

**Classifier quality.**
- Precision, recall, F1, confusion matrix; PR AUC beats ROC AUC when positives are rare

## 2. Ranking and aggregating ratings

**Sorting items by star ratings or votes when vote counts differ.**
- Bayesian average: pull items with few ratings toward the overall mean
- Wilson score lower bound for up/down votes (Evan Miller, "How Not To Sort By Average Rating")
- Time decay for "hot" lists (Hacker News and Reddit style formulas)

**Judging the quality of a ranked list (search, recommendations, retrieval for RAG).** Field: information retrieval.
- NDCG, MRR, MAP, precision@k, recall@k

**Merging several ranked lists into one.**
- Reciprocal rank fusion (common in hybrid keyword + vector search), Borda count

**Turning many people's votes into one choice.** Field: social choice theory.
- Approval voting, ranked-choice, Condorcet methods; Arrow's theorem explains why no method is perfect

## 3. Comparing and testing changes

**A/B tests.** Field: experimentation.
- Two-proportion z-test, Welch's t-test, Mann-Whitney U for skewed data
- Power analysis and minimum detectable effect: how many users a test needs before it starts

**Checking test results every day.** Field: sequential testing.
- SPRT, mixture SPRT / always-valid p-values, group sequential designs (O'Brien-Fleming boundaries), Bayesian A/B

**Finishing tests faster with the same users.**
- CUPED: uses each user's pre-test behavior to cut noise

**Testing many metrics or segments at once.** Field: multiple comparisons.
- Bonferroni, Holm, Benjamini-Hochberg (false discovery rate)

**Measuring impact when you can't randomize.** Field: causal inference.
- Difference-in-differences, regression discontinuity, synthetic control, propensity score matching, interrupted time series

**Comparing two models or prompts on the same test set.**
- McNemar's test (pass/fail per item), paired bootstrap, sign test

**An error bar for any metric with no textbook formula.**
- Bootstrap confidence intervals (scipy.stats.bootstrap)

## 4. Deciding under uncertainty

**Which option to show while still learning which is best.** Field: multi-armed bandits.
- Epsilon-greedy, UCB, Thompson sampling; contextual bandits (LinUCB) when the best option depends on the user

**When to stop looking and commit.** Field: optimal stopping.
- Secretary problem (look at the first ~37%, then take the next best)

**Whether more information is worth its cost.** Field: decision analysis.
- Expected value of information, expected value of perfect information

**Choosing between options on several criteria.** Field: multi-criteria decision analysis.
- Weighted scoring, analytic hierarchy process (AHP), Pareto front

## 5. Predicting

**Time until something happens (churn, conversion, failure) when some users haven't reached it yet.** Field: survival analysis.
- Kaplan-Meier curves, Cox proportional hazards
- Library: `lifelines`

**Customer lifetime value for non-subscription purchases.**
- BG/NBD or Pareto/NBD with Gamma-Gamma ("buy till you die" models)
- Libraries: PyMC-Marketing CLV module, older `lifetimes`

**Forecasting a metric over time.** Field: time series forecasting.
- Exponential smoothing (Holt-Winters), ARIMA, Prophet; judge with backtests and MASE

**Counts of rare events (incidents per day, signups per hour).**
- Poisson, negative binomial (when variance is larger than the mean)

**Per-group rates that jump around because groups are small (per store, per user, per prompt).**
- Hierarchical (multilevel) models, empirical Bayes shrinkage

## 6. Capacity, queues and allocation

**How many agents, workers or servers to keep wait times down.** Field: queueing theory.
- Little's Law (items in system = arrival rate × time in system), M/M/c queues, Erlang C for staffing

**Scheduling, routing, assigning work.** Field: operations research.
- Linear and integer programming, Hungarian algorithm (one-to-one assignment), vehicle routing

**Matching two sides (mentors and mentees, workers and jobs).**
- Stable matching (Gale-Shapley)

**Splitting a budget across channels.**
- Marketing mix modeling with adstock and saturation curves, marginal return per dollar

**Stock levels.**
- Newsvendor model, economic order quantity (EOQ)

**Fair sharing of a limited resource (API rate limits, GPU time).**
- Token bucket, leaky bucket, max-min fairness

## 7. Pricing, credit and markets

**Setting a price.**
- Price elasticity of demand, Van Westendorp price sensitivity meter, conjoint analysis (which features people pay for)

**Auctions and bidding.**
- Second-price (Vickrey), generalized second price (ad auctions)

**Splitting credit among contributors (channels, features, team members).**
- Shapley value (also behind SHAP for model explanations), Markov chain attribution for marketing

## 8. Detecting

**Unusual swings in a metric.** Field: statistical process control.
- Control charts (Shewhart, CUSUM, EWMA), seasonal decomposition (STL) then thresholds, median absolute deviation

**Data or model drift.**
- Population stability index (PSI), Kolmogorov-Smirnov test, Jensen-Shannon divergence

**The moment a metric's behavior changed.** Field: change point detection.
- PELT, Bayesian online change point detection; library: `ruptures`

**Duplicate records, fraud, made-up numbers.**
- Record linkage (Fellegi-Sunter), MinHash for near-duplicates, Benford's law for fabricated figures

## 9. Text, search and similarity

- Keyword relevance: TF-IDF, BM25
- Near-duplicate text: Jaccard similarity, MinHash, SimHash
- Fuzzy name matching: Levenshtein distance, Jaro-Winkler
- Grouping text by topic: clustering embeddings (HDBSCAN, k-means), BERTopic
- Counting at scale with little memory: HyperLogLog (distinct counts), Count-Min Sketch (frequencies), Bloom filter (membership)

## 10. Reliability and operations

- Uptime targets: SLOs, error budgets, burn-rate alerts
- Failure timing: MTBF, MTTR, Weibull analysis
- Retries: exponential backoff with jitter
- Parallel speedup limits: Amdahl's law

## 11. Traps and mental models

Check each against how the product measures and decides. These cost more than a missing method because they make a wrong answer look right.

- **Goodhart's law**: a metric that becomes a target stops measuring what it used to. Look for metrics the product rewards people or models for hitting.
- **Simpson's paradox**: a trend in every segment can reverse in the total. Look at any comparison across segments of different sizes.
- **Regression to the mean**: an extreme week is usually followed by a normal one, so a "fix" after a bad week looks better than it is.
- **Survivorship bias**: studying only the users, items or companies that stayed.
- **Selection bias**: opt-in surveys and reviews mostly hear from the extremes.
- **Base rate neglect**: a 99% accurate detector on a 1-in-1,000 event flags mostly false alarms.
- **Multiple comparisons**: test enough slices and one will "win" by chance.
- **Peeking**: stopping an A/B test the first time it looks significant inflates false wins.
- **Censoring**: averaging time-to-churn over only the users who churned understates it.
- **Law of small numbers**: small samples swing wildly; rank or alert on them with shrinkage or intervals.
- **Power laws**: a few users drive most usage, so means mislead; report medians and percentiles.
