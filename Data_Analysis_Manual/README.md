# Data Analysis Manual

A practical reference for aspiring data analysts: analytical thinking, data preparation, statistics, analytical methods, business metrics, and reporting.

Use data to answer a clear question, assess uncertainty, and support a decision that can be evaluated. Examples are illustrative.

**Suggested starting route:** [Questions Before Analysis](#questions-before-analysis) → [Data Quality Checks](#data-quality-checks) → [Exploratory Data Analysis](#exploratory-data-analysis) → [A Complete Analysis Workflow](#a-complete-analysis-workflow).

## Contents

1. [Purpose and Workflow](#purpose-and-workflow)
2. [Questions Before Analysis](#questions-before-analysis)
3. [Types of Analytics](#types-of-analytics)
4. [Data Types and Measurement](#data-types-and-measurement)
5. [Storage Options](#storage-options)
6. [Data Models and Joins](#data-models-and-joins)
7. [Pipelines and Data Management](#pipelines-and-data-management)
8. [Choosing ETL or ELT](#choosing-etl-or-elt)
9. [Data Quality Checks](#data-quality-checks)
10. [Cleaning and Preparation](#cleaning-and-preparation)
11. [Exploratory Data Analysis](#exploratory-data-analysis)
12. [Central Tendency and Distribution](#central-tendency-and-distribution)
13. [Aggregation and Simpson Paradox](#aggregation-and-simpson-paradox)
14. [Variability and Outliers](#variability-and-outliers)
15. [Probability and Sampling](#probability-and-sampling)
16. [Estimation and Uncertainty](#estimation-and-uncertainty)
17. [Hypothesis Testing and Experiments](#hypothesis-testing-and-experiments)
18. [Correlation and Causation](#correlation-and-causation)
19. [Choosing Analytical Methods](#choosing-analytical-methods)
20. [Regression Analysis](#regression-analysis)
21. [Classification](#classification)
22. [Clustering](#clustering)
23. [Factor Analysis](#factor-analysis)
24. [Cohorts Funnels and Retention](#cohorts-funnels-and-retention)
25. [Time Series and Period Comparisons](#time-series-and-period-comparisons)
26. [Raw Values and Trailing Averages](#raw-values-and-trailing-averages)
27. [Principal Component Analysis](#principal-component-analysis)
28. [NLP and Text Analysis](#nlp-and-text-analysis)
29. [Monte Carlo Simulation](#monte-carlo-simulation)
30. [Optimisation](#optimisation)
31. [Financial Metrics](#financial-metrics)
32. [Sales and Marketing Metrics](#sales-and-marketing-metrics)
33. [Customer and Product Metrics](#customer-and-product-metrics)
34. [Human Resources Metrics](#human-resources-metrics)
35. [Visualisation and Reporting](#visualisation-and-reporting)
36. [Tools and Reproducible Work](#tools-and-reproducible-work)
37. [A Complete Analysis Workflow](#a-complete-analysis-workflow)

## Purpose and Workflow

### What analysis is for

**Purpose:** Convert observations into evidence about performance, patterns, causes, and possible outcomes. Analysis is useful when it changes understanding or improves a decision.

| Stage | What you produce |
| --- | --- |
| Data | Recorded observations such as orders, surveys, events, or costs. |
| Information | Clean, organised measures with units, scope, and context. |
| Insight | An evidence based interpretation of what matters and why. |
| Action | A recommendation, owner, success measure, and next review. |

### The working cycle

1 Define → 2 Collect → 3 Validate → 4 Prepare → 5 Explore → 6 Analyse → 7 Communicate → 8 Monitor

**Iterate:** New evidence may change the question, data requirements, or method. Record the change rather than forcing the original story.

## Questions Before Analysis

Start with the decision. A clear brief prevents technically correct answers to the wrong problem.

| Ask | Record |
| --- | --- |
| Why do we need to know? | The business problem, affected people, and cost of inaction. |
| What decision will change? | Options, decision owner, deadline, and constraints. |
| What would success look like? | Primary metric, target, time window, and guardrails. |
| What could go wrong? | Risks, unintended effects, rollback criteria, and worries. |
| What data can answer this? | Sources, coverage, freshness, access, and known limits. |
| Who will use the result? | Audience, analytical literacy, format, and expected questions. |

### Make the question measurable

**Weak:** Why are sales bad?

**Better:** Why did net revenue fall in September versus August, by product and channel, and which change could recover it without lowering gross margin?

### Write a brief before querying

Decision • Hypothesis • Unit of analysis • Population • Period • Metric definition • Comparison • Deliverable • Owner

**Define the unit:** One row could represent a customer, order, order line, or event. These answer different questions.

**Learning agenda:** List what you know, what you assume, what evidence would change your view, and the next question to test.

## Types of Analytics

Choose the approach that matches the question and strength of evidence available.

| Type | Question | Typical output |
| --- | --- | --- |
| Descriptive | What happened? | Counts, rates, summaries, dashboards. |
| Diagnostic | What may explain it? | Segment and driver comparisons; tested explanations. |
| Predictive | What is likely next? | Forecasts, probabilities, prediction intervals. |
| Prescriptive | What should we do? | Action comparisons under goals and constraints. |

### Exploration and confirmation

**Exploratory data analysis:** Inspect distributions, relationships, missingness, and anomalies to generate hypotheses. EDA spans more than descriptive reporting.

**Confirmatory analysis:** Evaluate predefined hypotheses with a suitable design and uncertainty measures. Reusing exploration data can make findings look stronger than they are.

### Related terms

**Data mining:** Search large datasets for useful patterns. Validate findings on fresh data; searching many patterns creates false discoveries.

**Business intelligence:** Ongoing reporting and monitoring using consistent, governed definitions.

**Data science:** A broader practice including statistics, programming, prediction, experimentation, and deployment.

**Example:** Revenue fell 8% → the fall is concentrated in paid traffic → next month may stay weak → test a channel change while tracking margin.

**Evidence check:** A plausible diagnostic explanation is not automatically a causal finding. A prescription depends on costs, constraints, and causal assumptions.

## Data Types and Measurement

Data structure describes how information is organised. Measurement scale describes what comparisons and calculations mean.

| Structure | Example | Analytical implication |
| --- | --- | --- |
| Structured | Relational table of orders | Stable columns and keys; easy filtering and joins. |
| Semi structured | JSON events, XML, nested logs | Extract fields; handle nesting and changing schemas. |
| Unstructured | Text, images, audio | Create structured features or labels before analysis. |

| Scale or type | Example | Use |
| --- | --- | --- |
| Nominal categorical | Country, channel | Counts and proportions; no natural order. |
| Ordinal categorical | Low / medium / high | Ordered comparisons; gaps need not be equal. |
| Discrete numerical | Number of purchases | Count values; often nonnegative integers. |
| Continuous numerical | Duration, weight | Measured values; stored precision is limited. |
| Interval scale | Temperature in Celsius | Differences meaningful; zero is arbitrary. |
| Ratio scale | Revenue, age, distance | Differences and ratios meaningful; true zero. |

### Storage types are different

Integer • decimal • floating point • text • Boolean • date • timestamp • category. A numeric ID is a label, not a quantity; preserve leading zeros.

**Dates:** Store a consistent timezone, distinguish event time from load time, and use explicit date formats.

**Missing ≠ zero:** Unknown, not applicable, and observed zero require different handling. Define each in the data dictionary.

## Storage Options

Choose storage by workload, data structure, scale, governance, and access needs.

| Option | Best fit | Main tradeoff |
| --- | --- | --- |
| Files and spreadsheets | Small datasets, exchange, ad hoc work | Easy to start; manual edits and weak controls can hurt reliability. |
| Relational database | Operational records and transactions | Defined tables and constraints; supports SQL and consistent updates. |
| Data warehouse | Curated analytics across sources | Optimised analytical queries; modelling and refreshes need ownership. |
| Data lake | Raw structured and unstructured files | Flexible formats; poor governance can make data hard to trust. |
| Lakehouse | Lake storage with table management | Supports SQL and ML; capabilities depend on platform and design. |
| Data mart | Data focused on a department or subject | Convenient scope; reconcile definitions with shared data. |

### Schema and workload

**Schema on write:** Validate structure when writing. Schema on read: interpret structure when consuming. Real systems may use both at different stages.

**OLTP:** Transactional workload: many short reads and writes. OLAP: analytical workload: aggregations over many records.

**Columnar formats:** Parquet supports typed columns and efficient analytical reads. CSV is portable but does not preserve types. JSON supports nested records.

**Selection check:** Who owns it? Who can access it? How fresh must it be? What is the cost? Can changes be audited and recovered?

## Data Models and Joins

A reliable model makes the meaning of each row and relationship explicit.

| Term | Meaning |
| --- | --- |
| Grain | What one row represents, such as one order line. |
| Primary key | Column or columns that uniquely identify a row. |
| Foreign key | Column or columns referencing another table’s key. |
| Cardinality | Relationship shape: one to one, one to many, or many to many. |
| Fact table | Events or measurements at a declared grain. |
| Dimension table | Descriptive attributes such as customer, product, or date. |
| Schema | Defined fields, types, constraints, and relationships. |

### Common analytical design

**Star schema:** An order line fact table links to product, customer, and date dimensions. Each dimension key should be unique on the joined side.

**Database normalisation:** Separate repeated information into related tables to reduce update anomalies. Denormalisation adds redundancy to simplify or speed reads.

### Join behaviour

| Join | Returns |
| --- | --- |
| INNER | Only matched rows from both sides. |
| LEFT | Every left row; unmatched right fields become NULL. |
| FULL OUTER | Matched and unmatched rows from both sides. |
| CROSS | Every pair of rows; size is left count × right count. |

**Validate:** Check key uniqueness, unmatched keys, row counts, and totals before and after a join. Many to many matches can multiply revenue silently.

## Pipelines and Data Management

A pipeline moves data through repeatable steps from source to usable output.

| Concept | Purpose |
| --- | --- |
| Wrangling | Clean, reshape, combine, and organise raw data. |
| Integration | Align data across sources, identifiers, and definitions. |
| ETL | Extract → transform → load into the target. |
| ELT | Extract → load → transform inside the target environment. |
| Batch processing | Process accumulated records on a schedule. |
| Streaming | Process arriving events with low latency. |
| Orchestration | Schedule dependencies, retries, and monitoring. |
| Lineage | Track where data came from and how it changed. |

### Build for change

**Schema drift:** A source changes names, types, or structure. Both ETL and ELT can fail; neither guarantees successful loading. Detect changes and alert the owner.

**Incremental loading:** Process new or changed records using timestamps, change tracking, or a watermark. Handle late arrivals and corrections.

**Idempotency:** Rerunning a step should not create duplicate outputs. Use stable keys and controlled overwrite or upsert logic.

### Governance

**Data governance:** Assign owners, shared definitions, access controls, retention rules, and quality expectations.

**Privacy:** Collect only necessary data; restrict access, protect identifiers, and follow applicable consent and retention policies.

**Minimum documentation:** Source • owner • refresh schedule • grain • keys • transformations • tests • failure handling.

ETL versus ELT: The next section compares transformation location, advantages, costs, and situations where each approach fits.

## Choosing ETL or ELT

Choose where transformation happens by considering data sensitivity, target capacity, flexibility, cost, and recovery needs.

| Dimension | ETL | ELT |
| --- | --- | --- |
| Sequence | Transform before loading the target. | Load first; transform inside the target. |
| Advantages | Filter, validate, or mask before arrival; reduce target volume; offload target compute. | Make raw data available sooner; reuse it for new questions; use target compute for SQL transformations. |
| Disadvantages | Upfront rules can delay ingestion; new use cases may require reprocessing or re extraction. | Raw data needs stronger access controls; repeated scans and storage can increase cost. |
| Typical fit | Strict target data requirements; limited target compute; sensitive fields must be removed before loading. | Scalable analytical platform; multiple uses for raw data; frequent changes to transformation logic. |
| Failure handling | A failed transformation may block curated loading. Retain secure source or staging data for replay. | Raw loading and curated transformation can be separated; failed transforms can rerun on retained raw data. |

### Why one may be preferable

**ETL example:** Strip direct employee identifiers in a controlled staging system before loading workforce summaries into a shared reporting warehouse.

**ELT example:** Load access restricted event data into an analytical platform, then build reusable session, conversion, and retention tables with versioned SQL.

**Practical choice:** Many pipelines combine both: apply essential validation or masking before loading, then perform analytical transformations afterward.

**Neither is automatic:** Both can fail on schema drift, permissions, malformed records, or capacity. Compare total ingestion, storage, transformation, and maintenance costs; ELT is not inherently cheaper.

## Data Quality Checks

Trustworthy analysis starts with data that is fit for the specific decision.

| Dimension | Check | Typical warning |
| --- | --- | --- |
| Completeness | Missing values by field and segment | A channel stops sending events. |
| Uniqueness | Duplicate keys at intended grain | Repeated loads inflate order counts. |
| Validity | Types, ranges, accepted formats | Negative ages or impossible dates. |
| Consistency | Agreement across systems or fields | Different revenue definitions. |
| Accuracy | Compare to trusted records or samples | Amounts are shifted by a currency factor. |
| Timeliness | Latest event and load timestamps | Fresh load contains stale events. |
| Integrity | Keys, joins, relationships | Orphan orders or duplicated dimensions. |

### Profile before cleaning

**Record:** Rows, columns, date coverage, unique IDs, missing percentages, duplicates, ranges, and category frequencies. Break checks down by time and source.

**Reconcile:** Compare counts and financial totals with a trusted source using the same scope, period, and definition.

### Triage failures

**Critical:** Wrong grain, multiplied joins, missing periods, unit errors: stop affected conclusions and repair.

**Material:** Missing salaries or biased survey responses: assess whether conclusions change and qualify scope.

**Minor:** Inconsistent labels with a verified mapping: standardise and log the transformation.

**Quality report:** Issue • affected records • impact • treatment • owner • remaining limitation.

## Cleaning and Preparation

Preserve raw data. Make every change explicit and reproducible.

| Step | Action | Do not assume |
| --- | --- | --- |
| 1 Preserve | Keep an immutable raw copy and source metadata. | The cleaned file can replace the original. |
| 2 Standardise | Trim text; align units, currencies, date formats, and labels. | Every spelling variant is the same entity. |
| 3 Cast | Parse types and flag failed conversions. | Numeric looking IDs should be numbers. |
| 4 Deduplicate | Use grain and business keys; choose a documented survivor. | Every repeated customer is a duplicate. |
| 5 Handle missing | Investigate mechanism; choose exclusion, flagging, or imputation. | Missing means zero or is harmless. |
| 6 Review extremes | Check errors, valid rare events, and sensitivity. | Every outlier should be deleted. |
| 7 Validate | Recheck counts, totals, ranges, and joins. | A script finishing proves correctness. |

### Missingness mechanisms

**MCAR:** Missing completely at random. MAR: missingness explained by observed data. MNAR: missingness depends on unobserved or missing values. The mechanism is often uncertain.

**Treatment:** Complete case analysis can bias results. Mean or median imputation reduces variability; use only when justified and disclose it.

### Transform carefully

**Scaling:** Standardisation uses (x − mean) / SD; min max scaling uses (x − min) / (max − min). These differ from database normalisation.

**Leakage check:** Fit imputers, scalers, and encoders on training data only when validating a predictive model.

## Exploratory Data Analysis

Understand coverage, shape, groups, relationships, and anomalies before choosing a model.

| Pass | Inspect | Useful output |
| --- | --- | --- |
| Structure | Grain, keys, periods, types | Data dictionary and coverage summary. |
| One variable | Counts, quantiles, missingness, spread | Frequency table, histogram, box plot. |
| Two variables | Group gaps, correlations, cross tabs | Grouped summaries and scatter plots. |
| Multiple variables | Segment mix and interactions | Faceted charts and controlled comparisons. |
| Time | Trend, seasonality, gaps, breaks | Time plot and period alignment. |
| Anomalies | Rare values, jumps, contradictory records | Ranked investigation list. |

### Look below the average

**Segmentation:** Split by relevant attributes such as product, country, customer type, or channel. Show subgroup sample sizes.

**Simpson’s paradox:** An aggregate relationship can reverse within groups because group composition differs. Compare both overall and within segment results.

**Survivorship bias:** Analysing only remaining customers can hide why others left. Include the eligible population.

### Deliver an exploration summary

**Report:** Coverage and quality limits • key distributions • strongest patterns • top 3–5 anomalies • hypotheses to validate next.

**Anomaly priority:** Rank by business impact, size, persistence, and evidence quality. Separate data errors from real behaviour.

**Stop condition:** If the data cannot represent the target question, revise scope or collect better evidence.

## Central Tendency and Distribution

A typical value depends on distribution shape and the decision being made.

| Measure | Definition | Use and caution |
| --- | --- | --- |
| Mean | Sum of values / number of values | Uses all observations; sensitive to extremes. |
| Median | Middle ordered value; average of two middle values if needed | Useful for skewed salaries and transaction values. |
| Mode | Most frequent value or category | Useful for categories; multiple modes may exist. |
| Weighted mean | Sum of value × weight / sum of weights | Weights must match exposure or population meaning. |
| Quantile | Value below which a specified share falls | Percentiles divide into 100 parts; quartiles into four. |

**Illustrative example**

| Distribution | Shape | Interpretation |
| --- | --- | --- |
| Positive skew | Long right tail | High extreme values tend to pull the mean upward. |
| Symmetric | Balanced around the centre | For a normal distribution, mean, median, and mode coincide. |
| Negative skew | Long left tail | Low extreme values tend to pull the mean downward. |

**Skewness:** Positive skew has a long right tail; negative skew has a long left tail. The mean is pulled toward extremes. Mean–median ordering is typical, not a universal rule.

### Small example

**Order values 10, 10, 20, 30, 130:** Mean = 40; median = 20; mode = 10. One large order changes the mean substantially.

**Aggregation trap:** Combine rates using total numerators / total denominators. Do not average subgroup percentages unless that weighting answers your question.

**Example:** 1/10 and 90/100 give a combined 91/110 = 82.7%, not the unweighted average 50%.

Simpson’s paradox: A comparison can reverse when groups are pooled because their mixes differ. The fractions above show unequal weighting, not a reversal by themselves. The next section demonstrates both.

## Aggregation and Simpson Paradox

Unequal group sizes affect pooled rates. Simpson’s paradox is the stronger case where the direction of a comparison reverses after pooling.

### Connect to the previous example

**Weighting trap:** The rates 1/10 = 10% and 90/100 = 90% combine to 91/110 = 82.7%. The 100 person group contributes ten times the weight. Their simple average, 50%, answers a different question.

**Not yet a paradox:** Those two fractions alone contain no comparison that reverses. Simpson’s paradox needs groups, a comparison, and different group mixtures.

### Worked example of a reversal

| Customer segment | Campaign A conversions | Campaign B conversions |
| --- | --- | --- |
| High intent | 9/10 = 90% | 80/100 = 80% |
| Low intent | 20/100 = 20% | 1/10 = 10% |
| Pooled result | 29/110 = 26.4% | 81/110 = 73.6% |

**Within each segment:** A has the higher conversion rate. Overall, B looks better because most B users are high intent, while most A users are low intent.

**Equal mix comparison:** Giving each segment 50% weight yields A = 55% and B = 45%. This standardised comparison answers what performance would look like under that chosen mix.

### Principle for analysis

**Inspect both views:** Show subgroup rates, denominators, and the actual pooled rate. Decide whether the question concerns the observed population or a common comparison population.

**Do not infer causation:** The example demonstrates composition effects; it does not establish which campaign causes higher conversion. Adjust for relevant pre existing differences using an appropriate design.

## Variability and Outliers

Spread describes how different observations are. Uncertainty describes how precise an estimate is.

| Measure | Definition | Interpretation |
| --- | --- | --- |
| Range | Maximum − minimum | Simple; dominated by extreme values. |
| IQR | Q3 − Q1 | Spread of the middle 50%; robust to extremes. |
| Population variance | Mean squared distance from population mean | Squared units; divide by population size N. |
| Sample variance | Squared deviations from sample mean / (n − 1) | Estimates population variance under usual sampling conditions. |
| Standard deviation | Square root of variance | Typical spread around the mean, in original units. |
| Standard error of mean | Sample SD / square root of n | Uncertainty in the mean for independent observations. |

$$
\displaystyle s^2=\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1},\qquad \sigma^2=\frac{\sum_{i=1}^{N}(x_i-\mu)^2}{N}
$$

**Illustrative example**

| Illustrative normal distribution | Mean | Standard deviation | Shape |
| --- | --- | --- | --- |
| A | 0 | 0.6 | Narrower and taller |
| B | 0 | 1.2 | Intermediate spread |
| C | 0 | 2.0 | Wider and flatter |

**Outlier flag:** Values below Q1 − 1.5 × IQR or above Q3 + 1.5 × IQR are common screening flags. Investigate before changing them.

**Z score:** z = (x − mean) / SD expresses distance in SD units. It is less useful for strongly skewed data and is undefined when SD is zero.

**Caution:** The familiar 68–95–99.7% rule applies to approximately normal distributions; it is not a rule for arbitrary data.

## Probability and Sampling

A sample supports population claims only when the collection process and assumptions justify them.

| Term | Meaning |
| --- | --- |
| Population and sample | All units of interest versus the units observed. |
| Parameter and statistic | Population quantity versus a quantity computed from a sample. |
| Probability | A model of uncertainty, on a scale from 0 to 1. |
| Conditional probability | P(A given B): chance of A among cases where B holds. |
| Independence | Knowing one event does not change the probability of the other. |
| Expected value | Probability weighted average of possible outcomes. |

### Useful distribution families

**Bernoulli:** One binary outcome. Binomial: success count over a fixed number of independent trials with common success probability.

**Poisson:** Counts in a fixed exposure under a constant rate and suitable independence assumptions. Normal: symmetric continuous model; useful in many approximations.

### Collect a useful sample

**Random sample:** Select units by a known chance mechanism. Stratified sampling samples within groups; weighted estimates may be needed.

**Bias:** Convenience sampling, nonresponse, selection, and measurement errors can distort findings. A huge sample does not remove systematic bias.

**Survey design:** Use neutral wording, one idea per question, clear response options, and appropriate order randomisation. Pilot the survey and examine nonresponders.

**Bayes intuition:** Combine prior probability with how likely the observed evidence is under each explanation. Rare events can produce many false alarms even with accurate tests.

## Estimation and Uncertainty

Report an estimate with its uncertainty, practical meaning, and limits.

| Concept | What it tells you |
| --- | --- |
| Point estimate | A single value, such as estimated mean revenue. |
| Confidence interval | A procedure that covers the true parameter at its stated rate over repeated samples, under assumptions. |
| Margin of error | Half the width of a symmetric confidence interval. |
| Bootstrap | Repeatedly resample observed units to approximate estimator variability. |
| Effect size | Magnitude of a difference or relationship in useful units. |
| Statistical power | Probability of detecting a specified effect when it exists under the chosen design. |

### Read intervals correctly

**95% confidence interval:** The frequentist parameter is fixed; do not describe a computed interval as having a 95% probability of containing it. A Bayesian credible interval has a different interpretation.

**Illustration:** Estimated lift = 4 percentage points; interval = −1 to +9 points. Both a small decline and a useful improvement remain compatible with the estimate.

### Precision depends on design

**Sample size:** Larger independent samples usually improve precision. More rows from the same users do not equal more independent users.

**Central limit theorem:** Under suitable conditions, the sampling distribution of a mean approaches normality. The raw observations need not be normal.

**Bootstrap caution:** Resample at the independent unit or cluster. Simple row resampling can fail for time dependence, rare events, or biased samples.

**Decision check:** Compare plausible effects with the smallest worthwhile change, costs, and risk—not only whether an interval excludes zero.

## Hypothesis Testing and Experiments

Specify the question, test, and decision rules before looking at the result.

| Term | Meaning |
| --- | --- |
| Null hypothesis H0 | The reference claim, often no effect or no difference. |
| Alternative H1 | The competing claim; specify one sided or two sided in advance. |
| p value | Probability, assuming H0 and the model, of results at least as extreme as observed. |
| Alpha | Predefined Type I error threshold, often 0.05. |
| Type I error | Rejecting a true null hypothesis. |
| Type II error | Failing to reject a false null; power = 1 − beta. |

| Question | Common starting method | Check |
| --- | --- | --- |
| Two independent means | Welch t test | Independent units; distribution and sample size. |
| Paired measurements | Paired t test | Analyse within pair differences. |
| Three or more means | ANOVA or Welch ANOVA | Independence; variance assumptions vary. |
| Categorical association | Chi square; Fisher exact for sparse cases | Expected counts; independent units. |
| Rank based comparison | Mann–Whitney or Wilcoxon | Test interpretation depends on assumptions. |

### A/B test checklist

Randomise at the correct unit • define primary metric and guardrails • plan sample size and duration • check group assignment • analyse all assigned units when appropriate • report effect and interval.

**Avoid:** Repeated peeking without a valid sequential method; selecting winning metrics afterward; ignoring multiple comparisons. Use planned corrections or controlled testing procedures.

**Interpretation:** A p value is not the probability H0 is true or that the relationship happened by chance. Failure to reject is not proof of no effect.

## Correlation and Causation

Association describes a pattern. Causation asks what would change if you intervened.

| Concept | Use | Limit |
| --- | --- | --- |
| Pearson correlation | Linear association between numerical variables, from −1 to +1 | Sensitive to extremes; zero can hide nonlinear dependence. |
| Spearman correlation | Association between ranks; monotonic patterns | Does not measure only linear relationships. |
| Confounder | Influences both exposure and outcome | Can produce misleading associations. |
| Reverse causality | Outcome affects the proposed predictor | Direction cannot be inferred from association alone. |
| Selection bias | Inclusion depends on relevant characteristics | Observed sample may distort the relationship. |

### Example

**Observation:** Advertising spend and revenue rise together. This could reflect advertising impact, seasonal demand, or larger budgets assigned to already strong markets.

**Better evidence:** A well designed randomised experiment can isolate the intervention effect. Observational designs need explicit identification assumptions.

### When experiments are unavailable

**Difference in differences:** Compare changes in treated and comparison groups. Requires a credible parallel trends assumption and no relevant differential shocks.

**Matching and adjustment:** Compare similar observed groups or control covariates. Unmeasured confounding can remain.

**Causal language:** Use “associated with” for association. Claim “caused” only with a justified design and assumptions.

**Practical check:** Draw the proposed mechanism; list other explanations; identify what evidence could distinguish them.

## Choosing Analytical Methods

Start with a simple baseline. Use complexity only when it improves the answer.

| Method | Question answered | Main caution |
| --- | --- | --- |
| Regression | How does an outcome vary with predictors? | Model form, confounding, overfitting. |
| Classification | Which class or event is likely? | Class imbalance, threshold, leakage. |
| Clustering | Which observations are similar? | Scaling, distance, and stability; groups need interpretation. |
| Factor analysis | Which latent factors explain shared covariance? | Model assumptions and meaningful factor interpretation. |
| Cohort analysis | How do groups behave at the same lifecycle age? | Eligibility, comparable maturity, and cohort mix. |
| Time series analysis | How does a measure change over time? | Dependence, seasonality, breaks, future leakage. |
| Principal component analysis | Can correlated variables be summarised in fewer components? | Components maximise variance, not necessarily business meaning. |
| NLP and text analysis | What themes, entities, or sentiment appear in text? | Language, labelling quality, context, and validation. |
| Monte Carlo simulation | How might outcomes vary under uncertain inputs? | Results reflect input distributions and dependencies. |
| Optimisation | Which feasible action best meets an objective? | Constraints and uncertain effects must be credible. |

### Prediction vocabulary

**Feature engineering:** Create useful predictors from raw data. Supervised learning uses known targets; unsupervised learning seeks structure without target labels.

**Overfitting:** Learning noise or quirks that do not generalise. Regularisation and simpler models may help. Ensembles combine models but still require validation.

**Validation:** Separate train, validation, and test sets. Split by time or entity when needed. Keep the test set untouched until final evaluation.

**Evaluation:** Regression: MAE / RMSE. Classification: precision, recall, F1, calibration, and suitable curve metrics. Choose according to decision costs; accuracy alone can mislead.

## Regression Analysis

Model an outcome using one or more predictors. Prediction quality and causal interpretation are separate questions.

$$
Y=\beta_0+\beta_1X_1+\cdots+\beta_pX_p+\varepsilon
$$

**Y:** Outcome; X variables: predictors; β₀: intercept; β coefficients: modelled changes; ε: unexplained error. Predictions omit ε and use estimated coefficients.

**Fitting principle:** Ordinary least squares (OLS) chooses coefficients to minimise the sum of squared residuals. A residual is observed Y minus predicted Y.

**Illustrative example**

**Reading a regression plot:** each point is an observed predictor–outcome pair. The fitted line shows predicted outcomes; vertical differences between the observations and predictions are residuals.

| Output | Interpretation |
| --- | --- |
| Coefficient | Expected outcome change for one unit of a predictor, holding other included predictors fixed; depends on model form. |
| R squared | In sample fraction of outcome variation accounted for relative to the mean baseline, for standard OLS with an intercept. |
| Adjusted R squared | Penalises adding predictors that improve fit too little. |
| Residual standard error | Estimated residual spread in outcome units; distinct from coefficient standard errors. |
| Overall F test | Tests whether slopes are jointly zero under model assumptions; its p value does not prove causation. |

### Check before interpreting

**Inspect residuals:** Linearity, dependence, changing error variance, influential observations, and multicollinearity. Residual normality matters for some finite sample inference, not as a requirement on X.

**Validate predictions:** Use unseen data and report MAE or RMSE against a baseline. High training R² does not guarantee useful predictions.

**Logistic regression:** Models binary outcome probability via log odds. exp(coefficient) gives an odds ratio, not a probability difference.

## Classification

Predict a class or the probability of an event, such as churn, fraud, or a late payment.

**Principle:** Learn a relationship from labelled examples; produce probabilities or scores; choose a decision threshold according to the cost of errors.

**Key terms:** Target: observed class. Feature: input. Threshold: cutoff for predicting positive. TP/TN: correct positive/negative predictions. FP/FN: false positive/negative predictions.

**Illustrative example**

| Actual outcome | Predicted no | Predicted yes |
| --- | --- | --- |
| Actual no | 80 true negatives | 10 false positives |
| Actual yes | 5 false negatives | 25 true positives |

| Measure | Formula | Meaning |
| --- | --- | --- |
| Precision | TP / (TP + FP) | Of predicted positives, how many are correct? |
| Recall | TP / (TP + FN) | Of actual positives, how many are detected? |
| F1 | 2 × precision × recall / (precision + recall) | Harmonic balance of precision and recall. |
| Accuracy | (TP + TN) / all observations | Overall correctness; can hide poor minority detection. |

### Interpret and validate

**Example:** The matrix gives precision 25/35 = 71.4% and recall 25/30 = 83.3%. A threshold change trades missed positives against false alarms.

**Visualisations:** Confusion matrix; precision recall curve for imbalanced outcomes; ROC curve; calibration curve to compare predicted and observed probabilities.

**Best practice:** Use representative unseen data, split by time or entity where needed, check subgroup performance and probability calibration, and investigate leakage. Metrics with zero denominators are undefined.

## Clustering

Group observations by similarity when no target labels define the groups in advance.

**Principle:** Choose features, scaling, a distance or similarity measure, and a grouping algorithm. Interpret groups using their profiles and business usefulness.

**Key terms:** Cluster: a similarity group. Centroid: mean feature vector. k: requested cluster count. Distance: measure of separation. Noise: observations not assigned to a stable group in some methods.

**Illustrative example**

| Visualisation | What to inspect |
| --- | --- |
| Feature scatter plot | Points close together may form groups under the chosen distance measure. |
| Centroids or group profiles | Summarise how groups differ on the original features. |
| Projected scatter plot | Check whether apparent separation survives other views and stability tests. |

### A common method is k means

**Objective:** Minimise the sum of squared distances from observations to their assigned cluster centroids. Reassign observations and update centroids until a stopping rule is reached.

**Formula in words:** Within cluster sum of squares = sum, over every observation, of squared Euclidean distance to its assigned centroid.

**Other choices:** Hierarchical clustering builds nested groups; density based methods can find irregular clusters and mark noise. k means favours compact, roughly spherical groups.

### Evaluate and communicate

**Visualisations:** Feature scatter plots or two component projections; cluster profile heatmaps; dendrograms for hierarchical methods; silhouette plots.

**Silhouette:** For each observation, (b − a) / max(a, b), where a is mean distance within its group and b is the smallest mean distance to another group. Values near 1 indicate stronger separation.

**Best practice:** Scale meaningful numerical features, handle outliers, compare several cluster counts and seeds, and test stability. Attractive projected groups do not prove distinct natural customer types.

## Factor Analysis

Explain shared movement across observed variables with a smaller set of unobserved factors, often in surveys or attitude measurement.

**Principle:** Several observed responses may reflect the same underlying construct, such as perceived service quality. Factor analysis models their shared covariance, not all variation.

**Model:** Observed variable = intercept + sum of factor loading × factor score + unique error. Each variable has its own loadings and error.

**Key terms:** Latent factor: unobserved construct. Loading: link between variable and factor. Communality: variance accounted for by common factors. Uniqueness: remaining variable specific variance and error.

**Illustrative example**

| Observed survey item | Service factor loading | Price factor loading |
| --- | --- | --- |
| Helpful staff | 0.90 | 0.10 |
| Fast support | 0.80 | 0.20 |
| Fair price | 0.10 | 0.85 |
| Good value | 0.20 | 0.80 |

### Choose and interpret factors

**Exploratory factor analysis:** Explore how many factors may be needed and which variables load on them. Confirmatory factor analysis tests a specified measurement structure.

**Rotation:** Makes loading patterns easier to interpret. Orthogonal rotation keeps factors uncorrelated; oblique rotation allows correlation.

**Visualisations:** Loading heatmap; scree plot; path diagram for a specified factor model. Parallel analysis can support factor count selection.

### Checks and limitations

**Check:** Meaningful shared correlations, sample adequacy, estimator assumptions, cross loadings, factor stability, and whether the interpretation makes domain sense.

**Caution:** Factors are inferred from the model, not directly observed facts. Scaling and estimator choice matter; ordinal survey items may require suitable ordinal methods. Factor labels do not establish causes.

## Cohorts Funnels and Retention

Use the same eligible population and align observations by lifecycle age.

Cohort terms: Cohort size is the eligible starting population; cohort age is elapsed time since entry. Compare equivalent ages and observed windows.

**Illustrative example**

| Signup cohort | Month 0 | Month 1 | Month 2 | Month 3 |
| --- | --- | --- | --- | --- |
| January | 100% | 60% | 45% | 38% |
| February | 100% | 65% | 49% | Not yet observed |
| March | 100% | 70% | Not yet observed | Not yet observed |
| April | 100% | Not yet observed | Not yet observed | Not yet observed |

| Method | Definition | Example question |
| --- | --- | --- |
| Cohort analysis | Group units by a shared start date or characteristic | Do newer signup cohorts retain better at month 2? |
| Funnel analysis | Track eligible progression through defined steps | Where do users drop from signup to first value? |
| Segmentation | Compare groups based on relevant attributes | Which channel brings profitable customers? |
| Churn analysis | Measure loss of customers or activity under a fixed rule | Who stopped subscribing this month? |

### Define retention precisely

$$
\text{Day }n\text{ retention}=100\times\frac{\text{eligible cohort users returning on day }n}{\text{eligible day 0 cohort users}}
$$

**Choose the rule:** Exact day retention, rolling retention, and return within a window answer different questions. Define active behaviour, timezone, and eligibility.

**Right censoring:** Recent cohorts have not yet reached later periods. Mark future cells as unobserved; never count them as zero retention.

### Churn is a business definition

**Subscription:** Customer churn = customers lost during period / customers at start, with eligibility rules specified. Revenue churn is a different measure.

**Noncontractual businesses:** Inactivity is a proxy, not confirmed churn. Set a threshold based on purchase cadence and validate it; no universal 30 or 90 day rule applies.

**Funnel check:** Use unique units, explicit order and time windows, and consistent step denominators.

## Time Series and Period Comparisons

Align time windows before interpreting change. Time dependence affects both forecasting and uncertainty.

Method: Time series analysis models observations in time order. The following section explains smoothing and a basic decomposition.

**Illustrative example**

| Month | Illustrative raw value | Trailing 3 month mean |
| --- | --- | --- |
| 1 | 40.00 | Not enough completed months |
| 2 | 44.20 | Not enough completed months |
| 3 | 47.46 | 43.89 |
| 4 | 49.10 | 46.92 |
| 5 | 48.86 | 48.47 |
| 6 | 47.00 | 48.32 |

| Concept | Definition or use |
| --- | --- |
| Trend | Longer term direction. |
| Seasonality | Pattern recurring on a calendar frequency. |
| Cycle | Longer fluctuation without a fixed calendar length. |
| Rolling average | Mean over a moving window; trailing windows use past and current data. |
| Running total | Cumulative sum from a defined starting point. |
| MoM and YoY | Current month vs prior month; current period vs equivalent prior year period. |
| YTD | From the start of the year to the stated cutoff. |

$$
\text{Growth percent}=100\times\frac{\text{current}-\text{previous}}{\text{previous}}
$$

### Comparison rules

**Match exposure:** Compare equal durations, weekday mixes where relevant, and identical filters. Compare YTD with the same cutoff in the prior year.

**Handle zeros:** Percentage change is undefined if the previous value is zero. Negative baselines require a meaningful alternative interpretation.

**Forecasting:** Use chronological validation, compare with a seasonal naive forecast, and report prediction intervals. Avoid future information in features.

**Smoothing caution:** Rolling averages lag sudden changes and can hide anomalies. Display raw values alongside the smoother.

**Breaks:** Changes to tracking, pricing, definitions, or eligibility can mimic business trends. Annotate them.

## Raw Values and Trailing Averages

A trailing average complements the original time series by making the underlying direction easier to see.

**Three month formula:** Trailing average at month t = (value at t + value at t − 1 + value at t − 2) / 3. Use the current and two previous completed months.

**Example:** Monthly values 80, 140, 80 produce a trailing average of 100 in the third month. The temporary spike has less influence on the displayed direction.

| Display | Benefits | Drawbacks |
| --- | --- | --- |
| Raw monthly values | Shows actual levels, spikes, timing, and volatility; useful for incident checks and targets. | Noisy movements can hide direction and encourage overreaction. |
| Trailing 3 month mean | Smooths short term fluctuations; updates using only available past and current observations; useful for monitoring direction. | Lags turning points; spreads a one month event over three windows; can hide anomalies; loses the first two complete window estimates. |
| Both together | Preserves actual values while offering a trend guide; makes the smoothing effect visible. | Adds a second series; requires clear labels and enough contrast. |

### When three months makes sense

**Window choice:** Three monthly observations provide modest smoothing without a very long delay. It is a presentation choice, not a statistical requirement. Compare windows against the decision cadence and volatility.

**Not seasonal adjustment:** A three month mean does not remove a twelve month seasonal pattern. A conceptual additive decomposition is observed value = trend + seasonality + remainder; other series may need a multiplicative or log form.

### Guardrails

**Keep raw values:** Use raw values for actual period totals, alerts, and unusual events. Show the smoother alongside them when the question concerns direction.

**Rates:** For a pooled three month conversion rate, use total conversions / total eligible users. An unweighted mean of monthly rates answers a different question if monthly denominators differ.

**Time series tools:** Trend and seasonal plots; autocorrelation plots for lag dependence; seasonal naive baselines and chronological forecast tests. Do not use future months in a trailing feature.

## Principal Component Analysis

Principal component analysis compresses correlated numerical variables into fewer components while retaining as much variance as possible.

**Principle:** PC1 is the linear direction with the greatest variance. PC2 captures the greatest remaining variance while being orthogonal to PC1; subsequent components follow the same rule.

**Component score:** A weighted sum of centred input variables. Fit centring, scaling, and component weights on the training data when used in a prediction pipeline.

**Key terms:** Component: new axis. Weight: input contribution to that axis. Eigenvalue: component variance. Explained variance ratio: component variance / total variance.

**Illustrative example**

| Component | Explained variance | Cumulative explained variance |
| --- | --- | --- |
| PC1 | 60% | 60% |
| PC2 | 25% | 85% |
| PC3 | 10% | 95% |
| PC4 | 5% | 100% |

### How to apply it

**1 Prepare:** Handle missing data, centre variables, and usually standardise when units or scales differ. Do not include arbitrary numerical IDs.

**2 Retain:** Choose a component count using a scree plot, cumulative explained variance, and downstream validation. The example retains 85% with two components; this is not a universal target.

**3 Interpret:** Inspect weights and component scores. A score scatter plot can reveal structure but may hide distinctions in omitted components.

### Visualisations and limitations

**Use:** Scree or explained variance bar plot; cumulative variance curve; component score scatter plot; biplot with scores and variable directions.

**Caution:** High variance need not mean business importance or predictive value. Outliers can dominate components. PCA maximises total variance; factor analysis models shared covariance through latent factors.

## NLP and Text Analysis

Natural language processing (NLP) converts text into structured signals such as themes, entities, sentiment, or categories.

**Principle:** Prepare text for the task, represent its content, extract or predict useful information, and validate it against human reviewed examples.

**Key terms:** Token: text unit. Corpus: document collection. N gram: sequence of tokens. Embedding: numerical representation of meaning. Entity: a named item such as a product or company.

**Illustrative example**

| Illustrative theme | Documents mentioning theme |
| --- | --- |
| Delivery | 42 |
| Support | 31 |
| Pricing | 18 |

### A useful representation is TF IDF

**Formula:** TF IDF = term frequency × log(N / df). Here N is the number of documents and df is the number containing the term. This basic form has no smoothing; implementations may normalise or smooth it.

**Meaning:** Terms frequent in one document but rare across the corpus receive greater weight. Embeddings can capture contextual similarity beyond exact word overlap.

### Methods and visualisations

**Common tasks:** Keyword counts and rules; topic modelling; sentiment or intent classification; entity extraction; clustering by semantic similarity.

**Useful visuals:** Sorted theme frequency bars; theme trends over time; a theme by segment heatmap. Themes may overlap, so totals need not sum to document count.

**Best practice:** Retain negation and relevant context, handle language and duplicates, anonymise sensitive text, and evaluate on representative labelled samples. Sarcasm and domain specific wording can defeat generic sentiment tools.

**Caution:** Automated labels and generated summaries require review. Word clouds show prominence loosely and are weak for exact comparisons.

## Monte Carlo Simulation

Propagate uncertain inputs through a calculation to estimate a distribution of possible outcomes.

**Principle:** Specify input distributions and dependencies, draw many scenarios, calculate the outcome in each, and summarise the resulting distribution.

**Example model:** Profit = units sold × contribution per unit − fixed cost. Contribution per unit is selling price minus variable cost.

**Key terms:** Input distribution: model of uncertain values. Trial: one simulated scenario. Percentile: outcome threshold. Sensitivity: response to changing an input or assumption.

**Illustrative example**

**Reading an outcome histogram:** the horizontal axis shows simulated profit and the vertical axis counts scenarios. Values below zero are loss scenarios. The shape and spread show uncertainty conditional on the assumed input model.

### Read the results

**Probability estimate:** Estimated probability of a loss = number of trials with profit below zero / total trials. Mean simulated profit estimates expected profit under the input model.

**Report:** Median, selected percentiles, probability of crossing a business threshold, scenario assumptions, and sensitivity to influential inputs.

**Visualisations:** Outcome histogram or cumulative distribution; sensitivity or tornado chart; scatter plots of inputs against outcomes.

### Checks and limitations

**Dependence:** Price, demand, and costs may move together. Sampling them independently can create unrealistic scenarios or understate risk.

**Convergence:** Repeat or increase trials until summaries are sufficiently stable; record the random seed. More trials reduce simulation noise, not errors in assumptions.

**Caution:** A scenario distribution is conditional on the model. It is not a guarantee or an empirical probability merely because thousands of simulations were run.

## Optimisation

Choose decision variable values that maximise or minimise an objective while meeting explicit constraints.

**Key terms:** Decision variable: choice you control. Objective: score to improve. Constraint: limit. Feasible solution: satisfies all limits. Optimum: best feasible value for the specified problem.

### Small linear example

**Decision:** Choose production quantities x and y. Maximise profit 30x + 20y, subject to x + y ≤ 40, x + 2y ≤ 60, and x, y ≥ 0. Coefficients represent unit contributions and resource use.

**Illustrative example**

| Feasible corner point (x, y) | Profit = 30x + 20y |
| --- | --- |
| (40, 0) | 1,200 |
| (20, 20) | 1,000 |
| (0, 30) | 600 |
| (0, 0) | 0 |

**Solution:** The feasible area is shaded. The optimum is x = 40, y = 0, with profit 1,200 under these assumptions. Check corner points or use a solver; visual inspection does not scale to many variables.

### Method choices

| Approach | When it fits |
| --- | --- |
| Linear programming | Linear objective and constraints with continuous variables. |
| Integer programming | Some choices must be whole numbers or yes/no decisions. |
| Nonlinear optimisation | Objective or constraints include nonlinear relationships. |

**Visualisations:** Feasible region for two decisions; objective versus constraint tradeoffs; sensitivity charts. Use tables for larger allocation plans.

**Best practice:** Validate units, constraints, solver status, and sensitivity. Infeasible means no solution satisfies all limits; unbounded means the stated problem permits unlimited improvement.

**Caution:** An optimal allocation can still fail if predicted demand or treatment effects are wrong. Test robustness to plausible scenarios and include operational limits.

## Financial Metrics

Confirm accounting definitions, period, currency, and gross versus net values before calculating.

| Metric | Formula or definition | Interpretation |
| --- | --- | --- |
| Revenue | Sum of recognised sales; simple case price × quantity | Apply refunds, discounts, taxes, and recognition rules consistently. |
| Gross profit | Revenue − cost of goods sold | Amount after direct costs. |
| Gross margin percent | 100 × gross profit / revenue | Share of revenue retained after direct costs. |
| Operating income | Gross profit − operating expenses | Use the organisation’s expense classification. |
| Operating margin percent | 100 × operating income / revenue | Operating profitability before interest and tax. |
| EBITDA | EBIT + depreciation + amortisation | Not a cash flow measure; reconcile adjustments. |
| Net cash burn | Operating cash outflows − operating cash inflows | Positive value means operating cash consumption. |
| Runway months | Available cash / positive monthly net cash burn | Simplified estimate assuming burn stays stable. |

### Cash and profit differ

**Cash flow:** Timing of collections, supplier payments, working capital, investments, and financing can make cash movement differ from profit.

**Burn caution:** Operating expenses minus revenue is not generally cash burn. Starting cash minus ending cash also includes investing and financing flows unless adjusted.

### Read performance in context

**Compare:** Actual vs plan • same period last year • product and market mix • price, volume, and cost effects.

**Denominators:** Margins are undefined when revenue is zero. Negative revenue or profit needs context; percentage movements can be misleading.

**Example:** Revenue 100,000; COGS 60,000; OpEx 25,000 → gross margin 40%; operating margin 15%.

## Sales and Marketing Metrics

A metric is reliable only when attribution, eligibility, and timing are defined.

| Metric | Calculation | Important definition |
| --- | --- | --- |
| Pipeline coverage | Open pipeline value / sales target | Same closing period; distinguish raw from probability weighted pipeline. |
| Win rate percent | 100 × won deals / (won + lost deals) | Exclude still open deals; define close period or cohort. |
| Average deal size | Won deal value / number of won deals | Specify bookings or recognised revenue. |
| Sales cycle length | Mean or median days from start to close | Define start event and whether won or all closed deals. |
| CAC | Acquisition sales and marketing cost / new customers | Align acquisition timing and include agreed cost categories. |
| MQL volume | Count of marketing qualified leads | Qualification rule must be stable and documented. |
| MQL to SQL percent | 100 × cohort MQLs becoming SQLs / eligible MQLs | SQL here means sales qualified lead; allow conversion lag. |
| ROAS | Attributed advertising revenue / advertising cost | Revenue return; does not measure profit or incremental effect. |

### Channel analytics

**Compare:** Reach, engagement, conversion, acquisition cost, customer quality, and retention. Track cohort outcomes beyond the first sale.

**Attribution:** A rule or model assigns credit to channels. Attributed revenue is not necessarily revenue caused by advertising.

**Lag:** Spend today can create customers later. Same month CAC can be distorted; compare aligned cohorts or disclose the limitation.

**Example:** Ad cost 2,000; attributed revenue 8,000 → ROAS = 4×. Profitability still depends on margin, other costs, and incrementality.

## Customer and Product Metrics

Define activity and value in behavioural terms, then preserve the same definitions over time.

| Metric | Calculation or meaning | Check |
| --- | --- | --- |
| AOV | Order revenue / number of orders | Specify refunds, cancelled orders, and net or gross revenue. |
| ARPU | Revenue / eligible users in period | State whether users are active, all, or paying. |
| LTV | Expected customer contribution over a defined horizon | Use cohort economics, retention, margin, and discounting as needed. |
| Activation rate | 100 × users reaching first value / eligible new users | Define first value event and allowed time window. |
| Feature adoption | 100 × feature users / eligible active users | Define qualifying use and feature availability. |
| WAU / MAU | 100 × weekly active users / monthly active users | Use nested windows and the same active user definition. |
| NPS | Percent promoters − percent detractors | 9–10 promoters; 0–6 detractors; 7–8 passives. |

### Interpretation rules

**LTV caution:** Revenue based lifetime value differs from contribution based LTV. Simple revenue / churn shortcuts rely on stable behaviour and can mislead.

**NPS:** Ranges from −100 to +100. It measures reported likelihood to recommend, not satisfaction directly; response bias affects comparisons.

**Metric versus KPI:** A metric is any measure. A KPI is a priority measure tied to an objective. An OKR pairs an objective with measurable key results.

**Metric contract:** Name • owner • numerator • denominator • grain • period • exclusions • source • refresh • target • guardrail.

**Percentage points:** Conversion from 10% to 12% is +2 percentage points and +20% relative growth.

## Human Resources Metrics

Define population, employment status, reporting period, and eligibility consistently before comparing teams or periods.

| Metric | Formula or definition | Interpretation and checks |
| --- | --- | --- |
| Turnover rate | 100 × departures / average employee count | Share leaving during the period. State voluntary, involuntary, or all departures; use a consistent average headcount method. |
| Time to hire | Mean days from application to offer acceptance for accepted hires | Measures candidate process duration. State calendar or working days; median can reduce distortion from very slow hires. |
| Cost per hire | (Internal + external recruitment costs) / number of new hires | Define included costs and align costs and hires to the same hiring scope and period. |
| Absenteeism rate | 100 × unplanned absence hours / scheduled work hours | Share of scheduled time lost. Use equivalent units and consistent exclusions; separate planned leave. |
| Employee Net Promoter Score | eNPS = percent promoters − percent detractors | 0–10 workplace recommendation question: 9–10 promoters; 7–8 passives; 0–6 detractors. Range −100 to +100. |
| Training completion rate | 100 × eligible employees completing required training / eligible assigned employees | Define the assignment, completion criteria, deadline, and reporting cutoff. Track overdue learners separately. |

### Interpret the measures correctly

**Average headcount:** Use a time average where available. (Opening + closing headcount) / 2 is a simple approximation that may miss changes within the period.

**Employee feedback:** eNPS captures willingness to recommend the employer and may signal engagement; it is not a complete measure of satisfaction. Report response rates and protect confidentiality.

**Time to hire versus time to fill:** Time to fill usually starts at requisition approval or opening. Confirm the organisation’s definitions before comparing either measure.

### Useful visualisations

Turnover trend • tenure cohort retention heatmap • time to hire box plot • sorted cost per hire comparison • absence rate trend • completion by due date.

**Best practice:** Show denominators and segment carefully. Small teams can have volatile rates and privacy risks. Compare similar roles and hiring conditions; none of these metrics alone explains performance.

## Visualisation and Reporting

Choose a visual that makes the intended comparison easy, then state the implication clearly.

| Task | Useful visual | Design rule |
| --- | --- | --- |
| Compare categories | Sorted horizontal bar or dot plot | Order highest to lowest unless natural order matters. |
| Show a trend | Line chart | Keep time chronological; label gaps and breaks. |
| Show a distribution | Histogram or box plot | Explain bins; show sample size and outliers. |
| Show a relationship | Scatter plot | Use transparency for overlap; avoid causal claims. |
| Show composition | Stacked bars; 100% stacked bars | Use common categories and clarify denominator. |
| Compare two dimensions | Heatmap | Use a labelled scale and accessible contrast. |
| Show exact values | Small table | Align units, precision, and comparable columns. |

### Visual design checks

**Position and length:** Usually make precise comparisons easier than area, angle, or colour alone. Use colour to highlight meaning, not decorate.

**Axes:** Bars normally start at zero. Line and scatter axes may use a narrower range when clearly labelled and justified. Avoid deceptive dual axes.

**Accessibility:** Readable labels, sufficient contrast, direct labels, and colourblind friendly encoding. Avoid 3D effects and crowded legends.

**Audience:** Exploratory dashboards support investigation; explanatory visuals highlight a supported conclusion. Match detail to the reader’s task.

### Write a decision ready result

Finding → evidence → explanation → uncertainty → recommended action → owner and review date.

**Include:** Source, period, filters, denominator, comparison baseline, method, and material limitations. Separate observed facts from hypotheses.

## Tools and Reproducible Work

Use each tool where it adds control, speed, or clarity. Keep the analysis traceable.

| Tool | Best use | Good habit |
| --- | --- | --- |
| Excel or spreadsheets | Small ad hoc analysis, pivots, business review | Use structured tables; separate inputs, calculations, and outputs. |
| SQL | Retrieve, filter, join, and aggregate database data | Validate grain and joins; use explicit columns and readable CTEs. |
| Python or R | Cleaning, statistics, automation, modelling | Use functions, environments, and versioned scripts. |
| BI tools | Governed metrics, dashboards, interactive reporting | Centralise measures and document filter behaviour. |
| Notebooks | Exploration with code, output, and explanation | Restart and run all; remove hidden execution dependencies. |
| Git | Version scripts and review changes | Commit meaningful changes; keep secrets and sensitive data out. |

### SQL essentials

**SELECT / FROM / WHERE / GROUP BY / HAVING / ORDER BY:** WHERE filters rows before grouping; HAVING filters groups. COUNT(*) counts rows; COUNT(column) skips NULLs.

**Window functions:** Compute ranks, lagged values, or running totals without collapsing rows. Specify ordering and window frames; tied dates need a deterministic tie breaker.

**NULL:** Use IS NULL, not = NULL. COUNT DISTINCT and sums can hide missingness; define how unknowns affect each metric.

### Reproducibility checklist

Version source snapshots and code • record dependencies and parameters • document filters • set random seeds where relevant • log transformations • verify reruns • save outputs and limitations.

**Comments:** Explain business logic and reasons for unusual choices; avoid comments that only repeat obvious code.

**Tool boundary:** SQL can query files or embedded engines as well as server databases. Python can work with databases and many other formats.

## A Complete Analysis Workflow

Use this example to connect the cheatsheets into a practical routine.

### Illustrative revenue investigation

| Step | What the analyst does |
| --- | --- |
| 1 Frame | Decision: which channel change could recover revenue while protecting gross margin? |
| 2 Define | Net order revenue; completed orders; September vs August; same currency and timezone. |
| 3 Verify | Reconcile with finance; check refunds, incomplete days, duplicate orders, and channel joins. |
| 4 Explore | Split revenue into order count and average order value; inspect channel and product mix. |
| 5 Quantify | August: 1,000 × 100 = 100,000. September: 920 × 105 = 96,600. Revenue fell 3.4%. |
| 6 Decompose | At August AOV, fewer orders contribute −8,000. September AOV increase contributes +4,600. This decomposition depends on ordering. |
| 7 Investigate | Check traffic, conversion, customer mix, tracking changes, and campaigns. A volume contribution is not proof of cause. |
| 8 Decide and monitor | Test the proposed channel intervention; track revenue, margin, conversion, and customer quality. Assign an owner and review date. |

### Before handing over

Can another analyst reproduce it? Are the population, grain, time window, and denominators explicit? Do conclusions match the evidence? Are uncertainty and unresolved issues visible? Is the next action concrete?

### Reference basis

Developed from the supplied Statistics, Analysis Tools, Analytics, Notebook, Questions Before Action, and Regression Analysis documents. Definitions and examples have been clarified and extended for practical use.

**Professional habit:** Ask what would make the conclusion wrong, then run the most relevant check before recommending action.
