

# Mobile Game Product Analytics: Player Behaviour, Engagement & A/B Experimentation

An end-to-end product analytics project exploring mobile game player behaviour, gameplay engagement, virtual economy interactions, retention patterns, and A/B experimentation using **Google BigQuery SQL and Microsoft Power BI**.

---

## 1. Project Overview

Understanding player behaviour is essential for improving engagement, retention, and the overall gaming experience.

This project analyses two mobile gaming datasets to investigate player activity, gameplay patterns, retention trends, virtual economy interactions, and the impact of product changes on player retention.

The project combines exploratory data analysis, SQL-based transformations, statistical testing, and interactive Power BI dashboards to translate raw gaming event data into actionable product insights.

## 2. Business Objectives

- Analyse daily active users and player engagement patterns.
- Understand gameplay behaviour through starts, completions, failures, resets, and retries.
- Examine player retention across different cohort periods.
- Investigate rewarded advertisements and virtual currency interactions.
- Evaluate the impact of progression-gate placement on player retention through A/B testing.
- Translate analytical findings into product recommendations.

## 3. Datasets

### Dataset 1: Flood-It! — Player Behaviour & Gameplay Analytics

**Source:** Firebase Public Project — Google Analytics Event Data.

This dataset contains approximately 5.7 million gaming events from 15,175 unique pseudonymous players, covering June 12, 2018, to October 3, 2018.

**Analysis includes:**

- Daily Active Users (DAU)
- Player engagement and gameplay activity
- Quickplay starts, completions, failures, resets, and retries
- Cohort-based player retention
- Player engagement segmentation
- Rewarded advertisements
- Virtual currency spending and extra-step usage
- In-app purchase event activity

### Dataset 2: Cookie Cats — A/B Experimentation

**Source:** Cookie Cats Mobile Game A/B Testing Dataset.

The dataset contains 90,189 players assigned to two experiment groups:

- `gate_30`: Progression gate at level 30
- `gate_40`: Progression gate at level 40

**Key variables:**

- Player ID
- Experiment group
- Total game rounds
- Day 1 retention
- Day 7 retention

The objective is to evaluate whether changing the progression-gate placement affects player engagement and retention.

## 4. Tools & Technologies

| Tool | Application |
|---|---|
| Google BigQuery | Data exploration, SQL analysis and transformations |
| SQL | Data cleaning, aggregation, cohort analysis and A/B testing |
| Microsoft Power BI | Interactive dashboards and data visualisation |
| DAX | KPI calculations and analytical measures |
| Power Query | Data preparation and transformation |

## 5. Project Workflow

1. **Data Exploration:** Examined dataset structure, event types, player identifiers, distributions and data coverage.
2. **Data Quality Assessment:** Checked missing values, duplicate records, data consistency, table grain and relationships.
3. **SQL Analysis:** Developed analytical views for daily engagement, gameplay activity, retention and experimentation.
4. **Data Modelling:** Established relationships between date, player and analytical tables in Power BI.
5. **Dashboard Development:** Built four analytical dashboard pages to communicate product insights.
6. **Experimentation Analysis:** Compared experiment groups and conducted statistical significance testing.
7. **Product Recommendations:** Interpreted findings in the context of player retention and engagement.

## 6. Power BI Dashboards

The report contains four analytical pages.

### 01. Executive Overview

Provides a high-level view of player activity and retention.

**Key metrics:**
- Total Players
- Total Events
- Average Daily Active Users
- Day 1 Retention
- Day 7 Retention

Visualisations include daily active user trends, daily session activity and new-player activity trends.

### 02. Gameplay & Engagement

Explores how players interact with the game.

**Key areas:**
- Quickplay starts and completions
- Gameplay failures, resets and retries
- Gameplay event distribution
- Player engagement segments
- Daily gameplay activity

### 03. Monetisation & Virtual Economy

Examines player interactions with the game's virtual economy.

**Key areas:**
- Rewarded advertisement events
- Virtual currency spending
- Extra-step usage
- In-app purchase activity
- Daily monetisation-related event trends

*Note: The available event data supports analysis of monetisation-related activity, not actual revenue.*

### 04. A/B Experiment Analysis

Evaluates the impact of progression-gate placement on player retention using the Cookie Cats dataset.

**Key areas:**
- Experiment group comparison
- Day 1 and Day 7 retention
- Game-round distributions
- Player progression milestones
- Statistical significance testing

## 7. Key Findings

### Flood-It! — Player Behaviour

- Analysed approximately 5.7 million events across 15,175 unique pseudonymous players.
- Identified gameplay activity patterns across starts, completions, failures, resets and retries.
- Examined cohort-based retention to understand how player return behaviour changes over time.
- Identified rewarded advertisement and virtual currency interactions as important areas of virtual economy analysis.
- Observed that in-app purchase activity was limited to 27 events, making revenue-related conclusions inappropriate.

### Cookie Cats — A/B Experimentation

The experiment comparison produced the following findings:

| Metric | Gate 30 | Gate 40 |
|---|---:|---:|
| Players | 44,700 | 45,489 |
| Day 1 Retention | 44.82% | 44.23% |
| Day 7 Retention | 19.02% | 18.20% |

**Statistical findings:**

- Day 1 retention advantage for Gate 30: approximately 0.59 percentage points (p ≈ 0.0745).
- Day 7 retention advantage for Gate 30: approximately 0.82 percentage points (p ≈ 0.0016).
- The Day 7 difference is statistically significant at the 5% significance level.
- The Day 1 difference is not statistically significant at the 5% level.

**Product Recommendation:**

The analysed dataset provides evidence favouring the level 30 progression gate over the level 40 gate for Day 7 retention.

Moving the progression gate to level 40 was associated with lower Day 7 retention in this experiment.

## 8. Project Limitations

- The Flood-It! dataset covers a historical observation period and does not represent current player behaviour.
- Player IDs are pseudonymous; individual player identities are unavailable.
- New-player activity represents first observed activity in the available dataset, not verified registrations.
- Retention is calculated using observed activity on specific cohort days.
- In-app purchase event counts are insufficient for reliable revenue analysis.
- The Cookie Cats analysis evaluates an existing experiment dataset; it is not a newly conducted live experiment.
- Statistical significance indicates evidence of a difference in the analysed experiment, not a guarantee that the same effect will occur in every gaming environment.

## 9. Repository Structure

```text
mobile-game-product-analytics/
│
├── README.md
│
├── 01_BigQuery_SQL/
│   ├── 01_Flood_It/
│   └── 02_Cookie_Cats/
│
├── 02_PowerBI/
│   ├── Mobile_Game_Analytics.pbix
│   ├── DAX_Measures.md
│   └── Data_Model.png
│
├── 03_Dashboard_Screenshots/
│   ├── Executive_Overview.png
│   ├── Gameplay_Engagement.png
│   ├── Monetisation_Economy.png
│   └── AB_Experiment.png
│
└── 04_Documentation/
    ├── Project_Methodology.md
    ├── Data_Dictionary.md
    ├── Key_Findings.md
    └── Limitations.md
```

## 10. Conclusion

This project demonstrates the application of product analytics techniques to mobile gaming datasets, combining SQL-based analysis, data modelling, dashboard development, cohort retention analysis and statistical experimentation.

It explores how behavioural data can help product teams understand player engagement, evaluate product changes and make evidence-based decisions to improve player retention.

---

**Tools:** Google BigQuery | SQL | Microsoft Power BI | DAX | Power Query

**Project Category:** Product Analytics | Gaming Analytics | Business Intelligence | A/B Testing

# Mobile Game Product Analytics: Player Behaviour, Engagement & A/B Experimentation

An end-to-end product analytics project exploring mobile game player behaviour, gameplay engagement, virtual economy interactions, retention patterns, and A/B experimentation using **Google BigQuery SQL and Microsoft Power BI**.

---

## 1. Project Overview

Understanding player behaviour is essential for improving engagement, retention, and the overall gaming experience.

This project analyses two mobile gaming datasets to investigate player activity, gameplay patterns, retention trends, virtual economy interactions, and the impact of product changes on player retention.

The project combines exploratory data analysis, SQL-based transformations, statistical testing, and interactive Power BI dashboards to translate raw gaming event data into actionable product insights.

## 2. Business Objectives

- Analyse daily active users and player engagement patterns.
- Understand gameplay behaviour through starts, completions, failures, resets, and retries.
- Examine player retention across different cohort periods.
- Investigate rewarded advertisements and virtual currency interactions.
- Evaluate the impact of progression-gate placement on player retention through A/B testing.
- Translate analytical findings into product recommendations.

## 3. Datasets

### Dataset 1: Flood-It! — Player Behaviour & Gameplay Analytics

**Source:** Firebase Public Project — Google Analytics Event Data.

This dataset contains approximately 5.7 million gaming events from 15,175 unique pseudonymous players, covering June 12, 2018, to October 3, 2018.

**Analysis includes:**

- Daily Active Users (DAU)
- Player engagement and gameplay activity
- Quickplay starts, completions, failures, resets, and retries
- Cohort-based player retention
- Player engagement segmentation
- Rewarded advertisements
- Virtual currency spending and extra-step usage
- In-app purchase event activity

### Dataset 2: Cookie Cats — A/B Experimentation

**Source:** Cookie Cats Mobile Game A/B Testing Dataset.

The dataset contains 90,189 players assigned to two experiment groups:

- `gate_30`: Progression gate at level 30
- `gate_40`: Progression gate at level 40

**Key variables:**

- Player ID
- Experiment group
- Total game rounds
- Day 1 retention
- Day 7 retention

The objective is to evaluate whether changing the progression-gate placement affects player engagement and retention.

## 4. Tools & Technologies

| Tool | Application |
|---|---|
| Google BigQuery | Data exploration, SQL analysis and transformations |
| SQL | Data cleaning, aggregation, cohort analysis and A/B testing |
| Microsoft Power BI | Interactive dashboards and data visualisation |
| DAX | KPI calculations and analytical measures |
| Power Query | Data preparation and transformation |

## 5. Project Workflow

1. **Data Exploration:** Examined dataset structure, event types, player identifiers, distributions and data coverage.
2. **Data Quality Assessment:** Checked missing values, duplicate records, data consistency, table grain and relationships.
3. **SQL Analysis:** Developed analytical views for daily engagement, gameplay activity, retention and experimentation.
4. **Data Modelling:** Established relationships between date, player and analytical tables in Power BI.
5. **Dashboard Development:** Built four analytical dashboard pages to communicate product insights.
6. **Experimentation Analysis:** Compared experiment groups and conducted statistical significance testing.
7. **Product Recommendations:** Interpreted findings in the context of player retention and engagement.

## 6. Power BI Dashboards

The report contains four analytical pages.

### 01. Executive Overview

Provides a high-level view of player activity and retention.

**Key metrics:**
- Total Players
- Total Events
- Average Daily Active Users
- Day 1 Retention
- Day 7 Retention

Visualisations include daily active user trends, daily session activity and new-player activity trends.

### 02. Gameplay & Engagement

Explores how players interact with the game.

**Key areas:**
- Quickplay starts and completions
- Gameplay failures, resets and retries
- Gameplay event distribution
- Player engagement segments
- Daily gameplay activity

### 03. Monetisation & Virtual Economy

Examines player interactions with the game's virtual economy.

**Key areas:**
- Rewarded advertisement events
- Virtual currency spending
- Extra-step usage
- In-app purchase activity
- Daily monetisation-related event trends

*Note: The available event data supports analysis of monetisation-related activity, not actual revenue.*

### 04. A/B Experiment Analysis

Evaluates the impact of progression-gate placement on player retention using the Cookie Cats dataset.

**Key areas:**
- Experiment group comparison
- Day 1 and Day 7 retention
- Game-round distributions
- Player progression milestones
- Statistical significance testing

## 7. Key Findings

### Flood-It! — Player Behaviour

- Analysed approximately 5.7 million events across 15,175 unique pseudonymous players.
- Identified gameplay activity patterns across starts, completions, failures, resets and retries.
- Examined cohort-based retention to understand how player return behaviour changes over time.
- Identified rewarded advertisement and virtual currency interactions as important areas of virtual economy analysis.
- Observed that in-app purchase activity was limited to 27 events, making revenue-related conclusions inappropriate.

### Cookie Cats — A/B Experimentation

The experiment comparison produced the following findings:

| Metric | Gate 30 | Gate 40 |
|---|---:|---:|
| Players | 44,700 | 45,489 |
| Day 1 Retention | 44.82% | 44.23% |
| Day 7 Retention | 19.02% | 18.20% |

**Statistical findings:**

- Day 1 retention advantage for Gate 30: approximately 0.59 percentage points (p ≈ 0.0745).
- Day 7 retention advantage for Gate 30: approximately 0.82 percentage points (p ≈ 0.0016).
- The Day 7 difference is statistically significant at the 5% significance level.
- The Day 1 difference is not statistically significant at the 5% level.

**Product Recommendation:**

The analysed dataset provides evidence favouring the level 30 progression gate over the level 40 gate for Day 7 retention.

Moving the progression gate to level 40 was associated with lower Day 7 retention in this experiment.

## 8. Project Limitations

- The Flood-It! dataset covers a historical observation period and does not represent current player behaviour.
- Player IDs are pseudonymous; individual player identities are unavailable.
- New-player activity represents first observed activity in the available dataset, not verified registrations.
- Retention is calculated using observed activity on specific cohort days.
- In-app purchase event counts are insufficient for reliable revenue analysis.
- The Cookie Cats analysis evaluates an existing experiment dataset; it is not a newly conducted live experiment.
- Statistical significance indicates evidence of a difference in the analysed experiment, not a guarantee that the same effect will occur in every gaming environment.

## 9. Repository Structure

```text
mobile-game-product-analytics/
│
├── README.md
│
├── 01_BigQuery_SQL/
│   ├── 01_Flood_It/
│   └── 02_Cookie_Cats/
│
├── 02_PowerBI/
│   ├── Mobile_Game_Analytics.pbix
│   ├── DAX_Measures.md
│   └── Data_Model.png
│
├── 03_Dashboard_Screenshots/
│   ├── Executive_Overview.png
│   ├── Gameplay_Engagement.png
│   ├── Monetisation_Economy.png
│   └── AB_Experiment.png
│
└── 04_Documentation/
    ├── Project_Methodology.md
    ├── Data_Dictionary.md
    ├── Key_Findings.md
    └── Limitations.md
```

## 10. Conclusion

This project demonstrates the application of product analytics techniques to mobile gaming datasets, combining SQL-based analysis, data modelling, dashboard development, cohort retention analysis and statistical experimentation.

It explores how behavioural data can help product teams understand player engagement, evaluate product changes and make evidence-based decisions to improve player retention.

---

**Tools:** Google BigQuery | SQL | Microsoft Power BI | DAX | Power Query

**Project Category:** Product Analytics | Gaming Analytics | Business Intelligence | A/B Testing

# Mobile Game Product Analytics: Player Behaviour, Engagement & A/B Experimentation

An end-to-end product analytics project exploring mobile game player behaviour, gameplay engagement, virtual economy interactions, retention patterns, and A/B experimentation using **Google BigQuery SQL and Microsoft Power BI**.

---

## 1. Project Overview

Understanding player behaviour is essential for improving engagement, retention, and the overall gaming experience.

This project analyses two mobile gaming datasets to investigate player activity, gameplay patterns, retention trends, virtual economy interactions, and the impact of product changes on player retention.

The project combines exploratory data analysis, SQL-based transformations, statistical testing, and interactive Power BI dashboards to translate raw gaming event data into actionable product insights.

## 2. Business Objectives

- Analyse daily active users and player engagement patterns.
- Understand gameplay behaviour through starts, completions, failures, resets, and retries.
- Examine player retention across different cohort periods.
- Investigate rewarded advertisements and virtual currency interactions.
- Evaluate the impact of progression-gate placement on player retention through A/B testing.
- Translate analytical findings into product recommendations.

## 3. Datasets

### Dataset 1: Flood-It! — Player Behaviour & Gameplay Analytics

**Source:** Firebase Public Project — Google Analytics Event Data.

This dataset contains approximately 5.7 million gaming events from 15,175 unique pseudonymous players, covering June 12, 2018, to October 3, 2018.

**Analysis includes:**

- Daily Active Users (DAU)
- Player engagement and gameplay activity
- Quickplay starts, completions, failures, resets, and retries
- Cohort-based player retention
- Player engagement segmentation
- Rewarded advertisements
- Virtual currency spending and extra-step usage
- In-app purchase event activity

### Dataset 2: Cookie Cats — A/B Experimentation

**Source:** Cookie Cats Mobile Game A/B Testing Dataset.

The dataset contains 90,189 players assigned to two experiment groups:

- `gate_30`: Progression gate at level 30
- `gate_40`: Progression gate at level 40

**Key variables:**

- Player ID
- Experiment group
- Total game rounds
- Day 1 retention
- Day 7 retention

The objective is to evaluate whether changing the progression-gate placement affects player engagement and retention.

## 4. Tools & Technologies

| Tool | Application |
|---|---|
| Google BigQuery | Data exploration, SQL analysis and transformations |
| SQL | Data cleaning, aggregation, cohort analysis and A/B testing |
| Microsoft Power BI | Interactive dashboards and data visualisation |
| DAX | KPI calculations and analytical measures |
| Power Query | Data preparation and transformation |

## 5. Project Workflow

1. **Data Exploration:** Examined dataset structure, event types, player identifiers, distributions and data coverage.
2. **Data Quality Assessment:** Checked missing values, duplicate records, data consistency, table grain and relationships.
3. **SQL Analysis:** Developed analytical views for daily engagement, gameplay activity, retention and experimentation.
4. **Data Modelling:** Established relationships between date, player and analytical tables in Power BI.
5. **Dashboard Development:** Built four analytical dashboard pages to communicate product insights.
6. **Experimentation Analysis:** Compared experiment groups and conducted statistical significance testing.
7. **Product Recommendations:** Interpreted findings in the context of player retention and engagement.

## 6. Power BI Dashboards

The report contains four analytical pages.

### 01. Executive Overview

Provides a high-level view of player activity and retention.

**Key metrics:**
- Total Players
- Total Events
- Average Daily Active Users
- Day 1 Retention
- Day 7 Retention

Visualisations include daily active user trends, daily session activity and new-player activity trends.

### 02. Gameplay & Engagement

Explores how players interact with the game.

**Key areas:**
- Quickplay starts and completions
- Gameplay failures, resets and retries
- Gameplay event distribution
- Player engagement segments
- Daily gameplay activity

### 03. Monetisation & Virtual Economy

Examines player interactions with the game's virtual economy.

**Key areas:**
- Rewarded advertisement events
- Virtual currency spending
- Extra-step usage
- In-app purchase activity
- Daily monetisation-related event trends

*Note: The available event data supports analysis of monetisation-related activity, not actual revenue.*

### 04. A/B Experiment Analysis

Evaluates the impact of progression-gate placement on player retention using the Cookie Cats dataset.

**Key areas:**
- Experiment group comparison
- Day 1 and Day 7 retention
- Game-round distributions
- Player progression milestones
- Statistical significance testing

## 7. Key Findings

### Flood-It! — Player Behaviour

- Analysed approximately 5.7 million events across 15,175 unique pseudonymous players.
- Identified gameplay activity patterns across starts, completions, failures, resets and retries.
- Examined cohort-based retention to understand how player return behaviour changes over time.
- Identified rewarded advertisement and virtual currency interactions as important areas of virtual economy analysis.
- Observed that in-app purchase activity was limited to 27 events, making revenue-related conclusions inappropriate.

### Cookie Cats — A/B Experimentation

The experiment comparison produced the following findings:

| Metric | Gate 30 | Gate 40 |
|---|---:|---:|
| Players | 44,700 | 45,489 |
| Day 1 Retention | 44.82% | 44.23% |
| Day 7 Retention | 19.02% | 18.20% |

**Statistical findings:**

- Day 1 retention advantage for Gate 30: approximately 0.59 percentage points (p ≈ 0.0745).
- Day 7 retention advantage for Gate 30: approximately 0.82 percentage points (p ≈ 0.0016).
- The Day 7 difference is statistically significant at the 5% significance level.
- The Day 1 difference is not statistically significant at the 5% level.

**Product Recommendation:**

The analysed dataset provides evidence favouring the level 30 progression gate over the level 40 gate for Day 7 retention.

Moving the progression gate to level 40 was associated with lower Day 7 retention in this experiment.

## 8. Project Limitations

- The Flood-It! dataset covers a historical observation period and does not represent current player behaviour.
- Player IDs are pseudonymous; individual player identities are unavailable.
- New-player activity represents first observed activity in the available dataset, not verified registrations.
- Retention is calculated using observed activity on specific cohort days.
- In-app purchase event counts are insufficient for reliable revenue analysis.
- The Cookie Cats analysis evaluates an existing experiment dataset; it is not a newly conducted live experiment.
- Statistical significance indicates evidence of a difference in the analysed experiment, not a guarantee that the same effect will occur in every gaming environment.

## 9. Repository Structure

```text
mobile-game-product-analytics/
│
├── README.md
│
├── 01_BigQuery_SQL/
│   ├── 01_Flood_It/
│   └── 02_Cookie_Cats/
│
├── 02_PowerBI/
│   ├── Mobile_Game_Analytics.pbix
│   ├── DAX_Measures.md
│   └── Data_Model.png
│
├── 03_Dashboard_Screenshots/
│   ├── Executive_Overview.png
│   ├── Gameplay_Engagement.png
│   ├── Monetisation_Economy.png
│   └── AB_Experiment.png
│
└── 04_Documentation/
    ├── Project_Methodology.md
    ├── Data_Dictionary.md
    ├── Key_Findings.md
    └── Limitations.md
```

## 10. Conclusion

This project demonstrates the application of product analytics techniques to mobile gaming datasets, combining SQL-based analysis, data modelling, dashboard development, cohort retention analysis and statistical experimentation.

It explores how behavioural data can help product teams understand player engagement, evaluate product changes and make evidence-based decisions to improve player retention.

---

**Tools:** Google BigQuery | SQL | Microsoft Power BI | DAX | Power Query

**Project Category:** Product Analytics | Gaming Analytics | Business Intelligence | A/B Testing
