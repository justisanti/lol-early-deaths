---
layout: default
---

# &#x20;The Economic Cost of Early Deaths in League of Legends

**Name(s)**: Justin Santiago and Lana Pham-Nguyen

**Website Link**: ([https://justisanti.github.io/lol-early-deaths/](https://justisanti.github.io/lol-early-deaths/))

## Introduction

### General Introduction

League of Legends is a competitive multiplayer online battle arena (MOBA) game developed by Riot Games. Each match has two teams of five players trying to destroy the opposing team's Nexus. Every player takes one of five positions: **Top, Jungle, Mid, ADC (Attack Damage Carry), or Support**. All five contribute to winning but each role has different responsibilities and different ways of earning gold: Top and Mid players farm minions and trade in their lane, Junglers earn gold from neutral monsters and objectives while moving between lanes, ADCs farm heavily to buy damage items for the late game, and Supports focus on vision and protection so they have the fewest opportunities to earn gold by farming.

Gold allows players to purchase items that strengthen their champions, making an economic lead over their opponent a meaningful competitive advantage. One early setback is dying as a death interrupts farming, gives the opponent gold, and hands the other team map control. Because positions earn gold in such different ways, the economic cost of an early death may not be the same for every role.

Why should anyone care about an early death? For players and coaches, understanding how early-game setbacks relate to later economic disadvantages can help inform gameplay strategies and decision-making. Although avoiding early deaths is common advice in League of Legends, the relationship between early deaths and gold disadvantage may vary across positions. For this project, we use professional match data from [Oracle's Elixir](https://oracleselixir.com/) (2022). We study individual players and the relationship between deaths in the first 10 minutes and gold difference relative to their opposing counterpart at 20 minutes.

**Central research question:** How does the number of deaths a player experiences within the first 10 minutes of a League of Legends match relate to their gold difference at 20 minutes, and does this relationship differ across player positions?

We investigate this with two complementary analyses:

1. **Statistical investigation:** is there a negative linear association between `deathsat10` and `golddiffat20`, and does that association differ significantly across the five positions (an interaction between early deaths and position)?
2. **Predictive investigation:** can early-game performance (deaths, gold, CS, and XP differences at 10 minutes) and position predict `golddiffat20`, and does the model perform equally well across positions? We expect `golddiffat10` to carry most of the predictive information, with deaths and position adding some on top.

### Introduction of Columns

The dataset contains gameplay metrics and match information from professional League of Legends esports matches played in 2022. The raw dataset contains **150,228 rows and 165 columns across 12,519 matches**. Each match is represented by 12 rows: one for each of the 10 players and one summary row for each of the two teams.

After removing team-level observations and observations missing the statistics required for our primary analysis, our cleaned analytical dataset contains **105,950 individual player observations across 10,595 matches**, with 21,190 observations for each of the five player positions.

The following columns are particularly relevant to our analysis:

- `gameid`: A unique identifier for each individual match. It lets us tell matches apart and account for players who played in the same match.
- `participantid`: Identifies a participant (a specific player or team row) within a match.
- `side`: The team a player or team row belongs to, either Blue or Red.
- `position`: The role a player plays on their team: top, jungle (`jng`), mid, bottom (`bot`, the ADC), or support (`sup`). Team summary rows are labeled `team`.
- `deathsat10`: The number of deaths a player has accumulated within the first 10 minutes of a match. This is our primary explanatory variable.
- `golddiffat10`: The player's gold minus the gold of their opposing counterpart (the player in the same position on the other team) at 10 minutes.
- `csdiffat10`: The difference in creep score (minions and neutral monsters killed, a measure of farming) between a player and their opposing counterpart at 10 minutes.
- `xpdiffat10`: The difference in experience points between a player and their opposing counterpart at 10 minutes. Experience drives champion level and progression.
- `golddiffat20`: The player's gold minus the gold of their opposing counterpart at 20 minutes. This is our primary response variable.
- `csdiffat20`, `xpdiffat20`: The same creep score and experience differences, measured at 20 minutes.

And the following columns are used for book-keeping:

- `gamelength`: The length of the match in seconds. We use it in the missingness analysis.
- `towers`: The number of towers a team destroyed. We use it in the missingness analysis.
- `datacompleteness`: Indicates the completeness of the recorded match data.
- `league`: Identifies the league or tournament in which the match was played.

Throughout our analysis, gold difference refers to a player's accumulated gold relative to their opposing counterpart, rather than their total gold. A negative value indicates an economic disadvantage, a positive value indicates an economic advantage, and zero indicates that both players have accumulated the same amount of gold.

|         |            **gameid** | **datacompleteness** | **url** | **league** | **...** | **deathsat25** | **opp_killsat25** | **opp_assistsat25** | **opp_deathsat25** |
| ------: | --------------------: | -------------------: | ------: | ---------: | ------: | -------------: | ----------------: | ------------------: | -----------------: |
|   **0** | ESPORTSTMNT01_2690210 |             complete |     NaN |       LCKC |     ... |            1.0 |               0.0 |                 2.0 |                0.0 |
|   **1** | ESPORTSTMNT01_2690210 |             complete |     NaN |       LCKC |     ... |            2.0 |               1.0 |                 5.0 |                1.0 |
|   **2** | ESPORTSTMNT01_2690210 |             complete |     NaN |       LCKC |     ... |            0.0 |               3.0 |                 4.0 |                3.0 |
| **...** |                   ... |                  ... |     ... |        ... |     ... |            ... |               ... |                 ... |                ... |
|   **7** | ESPORTSTMNT01_2690210 |             complete |     NaN |       LCKC |     ... |            3.0 |               1.0 |                 3.0 |                0.0 |
|   **8** | ESPORTSTMNT01_2690210 |             complete |     NaN |       LCKC |     ... |            0.0 |               2.0 |                 1.0 |                2.0 |
|   **9** | ESPORTSTMNT01_2690210 |             complete |     NaN |       LCKC |     ... |            2.0 |               1.0 |                 3.0 |                2.0 |

10 rows × 165 columns

## Data Cleaning and Exploratory Data Analysis

We cleaned the raw dataset to retain only the observations and variables relevant to our research questions. Each cleaning step was informed by the structure of the dataset and the nature of our analysis:

1. **Selected relevant columns:** We retained `gameid`, `participantid`, `side`, `deathsat10`, `position`, `csdiffat10`, `golddiffat10`, `xpdiffat10`, `csdiffat20`, `golddiffat20`, and `xpdiffat20`. The original dataset contains 165 columns, many of which are not relevant to our primary research question.
2. **Standardized position labels:** We mapped the original position labels (`top`, `jng`, `mid`, `bot`, and `sup`) to five standardized positions: Top, Jungle, Mid, ADC, and Support. This improves readability and consistency throughout our visualizations and statistical analyses.
3. **Removed team-level observations:** Oracle's Elixir records two additional summary rows per match, one for each team, alongside the ten individual player rows. Since our unit of analysis is an individual player relative to their opposing counterpart, we excluded these team-level observations.
4. **Converted gameplay statistics to numerical data types:** We converted quantitative gameplay statistics to numeric values to ensure compatibility with statistical calculations, visualizations, and predictive models. Any invalid numerical entries were converted to missing values.
5. **Removed observations missing essential statistics:** We dropped rows missing `deathsat10` or `golddiffat20`, as both variables are essential to our primary research question. Missing timeline statistics appear to be associated with data collection practices and shorter match durations, which we investigate further in Step 3. Missingness occurs at the match level for these variables, allowing us to remove incomplete matches while preserving opposing player pairs.

The resulting cleaned dataset contains **105,950 individual player observations across 10,595 matches**, with ten players per match and 21,190 observations per position.

**Limitations:** Matches without recorded timeline statistics are excluded, the majority of which come from the LPL, LDL, DCup, and ASCI leagues. Additionally, 36 short matches with durations of at most 1,138 seconds are excluded because they lack recorded 20-minute gold differences. Consequently, our findings may not generalize to underrepresented leagues or unusually short matches. Our initial exploratory and hypothesis-testing analyses also do not explicitly account for opponent deaths, which may influence gold difference. However, opponent performance is incorporated into our later predictive modeling.

This cleaned DataFrame serves as the foundation for our exploratory analysis, hypothesis tests, and predictive models. Later sections may use modified copies to incorporate additional features relevant to their objectives.

<pre>Original dataset shape: (150228, 11)
Cleaned dataset shape: (105950, 11)

Position counts:
position
Top        21190
Jungle     21190
Mid        21190
ADC        21190
Support    21190
Name: count, dtype: int64

Unique positions:
[&#x27;Top&#x27; &#x27;Jungle&#x27; &#x27;Mid&#x27; &#x27;ADC&#x27; &#x27;Support&#x27;]</pre>

|       |            **gameid** | **participantid** | **side** | **deathsat10** | **...** | **xpdiffat10** | **csdiffat20** | **golddiffat20** | **xpdiffat20** |
| ----: | --------------------: | ----------------: | -------: | -------------: | ------: | -------------: | -------------: | ---------------: | -------------: |
| **0** | ESPORTSTMNT01_2690210 |                 1 |     Blue |            0.0 |     ... |          -44.0 |            1.0 |            168.0 |         -347.0 |
| **1** | ESPORTSTMNT01_2690210 |                 2 |     Blue |            0.0 |     ... |          432.0 |          -26.0 |            146.0 |        -1082.0 |
| **2** | ESPORTSTMNT01_2690210 |                 3 |     Blue |            0.0 |     ... |           71.0 |            3.0 |           -462.0 |         -270.0 |
| **3** | ESPORTSTMNT01_2690210 |                 4 |     Blue |            0.0 |     ... |          265.0 |          -70.0 |          -1210.0 |        -2345.0 |
| **4** | ESPORTSTMNT01_2690210 |                 5 |     Blue |            0.0 |     ... |         -587.0 |            8.0 |            414.0 |         -903.0 |

5 rows × 11 columns

### Univariate Data: Distribution of Early Deaths

{% for graph in site.static_files %}
{% if graph.path contains '/assets/Distribution_of_PlayerD' and graph.extname == '.html' %}
<iframe src="{{ graph.path | relative_url }}" width="100%" height="550" style="border: 0;" loading="lazy" title="Distribution_of_PlayerD"></iframe>
{% endif %}
{% endfor %}

Here we see that the distribution of early deaths is strongly right-skewed, with 65.6% of player observations recording zero deaths and 26.7% recording exactly one death within the first 10 minutes. Only 7.8% record two or more deaths, and approximately 1.2% record three or more. This indicates that multiple early deaths are relatively uncommon in the observed professional matches. Given the low frequency of higher death counts, we group observations into zero, one, and two or more deaths in our subsequent exploratory analyses.

### Univariate Data: Distribution of Gold Differences at 20 Minutes

{% for graph in site.static_files %}
{% if graph.path contains '/assets/Distribution_of_GoldDiff' and graph.extname == '.html' %}
<iframe src="{{ graph.path | relative_url }}" width="100%" height="550" style="border: 0;" loading="lazy" title="Distribution_of_GoldDiff"></iframe>
{% endif %}
{% endfor %}

<pre>mean                           0.00
median                         0.00
std                         1462.77
skew                           0.00
1st percentile             -3729.02
99th percentile             3729.02
min                        -9835.00
max                         9835.00
share ahead (&gt; 0)              0.50
share behind (&lt; 0)             0.50
share with |diff| &gt; 3000       0.05</pre>

Here we see the distribution of gold differences at 20 minutes is symmetric and centered at zero, with both a mean and median of zero. This symmetry follows from how gold difference is calculated: one player's gold advantage is exactly their opposing counterpart's gold disadvantage. Despite being centered at zero, the distribution exhibits substantial variability, with a standard deviation of approximately 1,463 gold. The middle 98% of observations fall between approximately −3,729 and 3,729 gold, while about 5% have an absolute gold difference exceeding 3,000. The most extreme gold difference is 9,835.

This variability motivates our investigation into whether early deaths help explain differences in players' economic standing at 20 minutes.

### Bivariate Analysis: Gold Difference by Position and Early Deaths

{% for graph in site.static_files %}
{% if graph.path contains '/assets/GoldDiff_by_POS' and graph.extname == '.html' %}
<iframe src="{{ graph.path | relative_url }}" width="100%" height="630" style="border: 0;" loading="lazy" title="GoldDiff_by_POS"></iframe>
{% endif %}
{% endfor %}

**The horizontal dashed line at zero represents equal gold between a player and their opposing counterpart.** We constructed a grouped box plot to examine the relationship between early deaths and gold difference at 20 minutes across all five player positions. Observations were grouped into zero, one, and two or more early deaths due to the low frequency of higher death counts. Across all five positions, the median gold difference decreases as the number of early deaths increases. Among players with two or more early deaths, the median gold difference ranges from approximately −470 gold for Support to −1,346 gold for ADC. Support also exhibits a narrower interquartile range, indicating less variability in gold differences compared to other positions.

These patterns suggest that early deaths are negatively associated with subsequent gold differences and that the strength of this relationship may vary by position. This motivates our hypothesis tests in Step 4, where we formally investigate both relationships.

### Interesting Aggregates

#### Average Gold Difference by Position and Number of Early Deaths

We grouped player observations by position and number of early deaths (0, 1, or 2+) to calculate their average gold difference at 20 minutes. We then constructed a pivot table to compare average gold differences across positions and death groups, including the differences between players with zero early deaths and those with one or multiple early deaths. This allows us to explore whether the relationship between early deaths and subsequent gold differences varies by position.

| **death_group** | **0 Deaths** | **1 Death** | **2+ Deaths** | **2+ vs. 0 Deaths** | **1 vs. 0 Deaths** |
| --------------: | -----------: | ----------: | ------------: | ------------------: | -----------------: |
|    **position** |              |             |               |                     |                    |
|         **Top** |        284.7 |      -311.7 |       -1191.8 |             -1476.5 |             -596.4 |
|      **Jungle** |        234.4 |      -269.8 |        -811.4 |             -1045.8 |             -504.2 |
|         **Mid** |        198.4 |      -345.3 |        -997.8 |             -1196.2 |             -543.7 |
|         **ADC** |        266.1 |      -404.4 |       -1292.1 |             -1558.2 |             -670.5 |
|     **Support** |        146.0 |      -145.0 |        -483.5 |              -629.5 |             -291.0 |

Across all five positions, players with no early deaths are ahead in gold on average, while players with one early death are behind, and players with two or more early deaths exhibit an even larger gold disadvantage. ADC and Top show the largest differences between the zero-death and two-or-more-death groups (approximately 1,500 gold), while Support shows the smallest difference (approximately 630 gold). These patterns suggest that the relationship between early deaths and gold difference may vary by position.

## Assessment of Missingness

### 1. NMAR Analysis

We want to know whether any missing values could depend on the (unobserved) value itself, which is what makes data *Not Missing At Random (NMAR)*. We start by measuring how much is missing in the six variables most relevant to our questions: `deathsat10`, `golddiffat20`, `position`, `golddiffat10`, `csdiffat10`, and `xpdiffat10`. We prioritize `deathsat10` and `golddiffat20`. The table uses **player rows only** (team summary rows excluded).

<pre>Player rows in raw data: 125,190</pre>

|                  | **n_missing** | **pct_missing** |
| ---------------: | ------------: | --------------: |
|   **deathsat10** |         18880 |           15.08 |
| **golddiffat20** |         19240 |           15.37 |
|     **position** |             0 |            0.00 |
| **golddiffat10** |         18880 |           15.08 |
|   **csdiffat10** |         18880 |           15.08 |
|   **xpdiffat10** |         18880 |           15.08 |

<pre>Player rows missing ANY 10-min stat: 18,880
Player rows missing ALL 10-min stats: 18,880

Rows with deathsat10 recorded but golddiffat20 missing: 360 (36 matches)
Game length (seconds) of those matches:
count      36.0
mean     1078.2
std        60.1
min       933.0
25%      1044.2
50%      1109.5
75%      1116.2
max      1138.0

Game length (seconds) of all other matches, for comparison:
count    10595.0
mean      1905.0
std        337.0
min       1141.0
25%       1663.5
50%       1866.0
75%       2106.0
max       3577.0</pre>

<pre>deathsat10 missing vs. datacompleteness (one row per match):
deathsat10_missing  False  True    All
datacompleteness                      
complete            10631     0  10631
partial                 0  1888   1888
All                 10631  1888  12519

Share of matches missing deathsat10, by league (top 10):
        n_matches  share_missing
league                          
ASCI           74           1.00
DCup           75           1.00
LPL           786           1.00
LDL           939           1.00
WLDs          155           0.09
CT             26           0.00
PGC           563           0.00
LLA           187           0.00
LMF           320           0.00
CBLOLA        216           0.00</pre>

**Our assessment: we see no evidence that the six columns above are NMAR.** Their missingness is well explained by things we can observe. (We did not assess the other columns in the raw data.)

- **10-minute statistics:** 18,880 player rows (15.08%) are missing `deathsat10`, and exactly the same rows are missing all of `golddiffat10`, `csdiffat10` and `xpdiffat10`.
- **Data completeness:** all 1,888 matches missing `deathsat10` are labeled `partial`, and none of the 10,631 `complete` matches is missing it.
- **League:** every match in the **LPL (786), LDL (939), DCup (75) and ASCI (74)** is missing it. These account for 1,874 of the 1,888 matches, and most of the rest come from WLDs (9% missing). This points to how certain leagues' data was collected, not to how many deaths occurred.
- **`golddiffat20`:** 360 additional player rows (36 matches) have 10-minute data but no 20-minute value. All 36 lasted at most 1,138 seconds, while every match with a 20-minute value lasted at least 1,141 seconds. Game length therefore explains this missingness.
- **`position`:** it has no missing values among player rows.

The observed missingness patterns are consistent with Missing At Random (MAR), as missingness is strongly associated with observed variables such as league, data completeness, and match duration. The simultaneous absence of multiple timeline statistics suggests that missingness may arise from differences in data collection practices rather than the unobserved gameplay statistics themselves.

However, we cannot conclusively rule out Not Missing At Random (NMAR) using the observed data alone. Additional documentation from Oracle's Elixir regarding its data collection procedures and the availability of timeline statistics across leagues would help us better understand the underlying missingness mechanism.

### 2. Missingness Dependency

Missingness occurs at the **match level**: in every match either all rows have recorded values or all are missing, and no match is partially missing. To avoid repeated observations inflating our sample size, the permutation tests below use one row per match:

- kept only team summary rows (`position == "team"`) and only the **Blue** team row, indexed by `gameid`;
- created `deathsat10_missing` (True = missing);
- kept `gamelength` and `towers` as the variables to test the missingness against, and **kept** matches with missing `deathsat10`, since they are the focus.

Missingness occurs at the match level, meaning that either all rows within a match have recorded `deathsat10` values or all rows are missing them. To avoid counting the same match multiple times and artificially inflating our sample size, we retained only the Blue team summary row for each match. Since both teams share the same match duration and missingness status, selecting the Blue team provides a consistent way to obtain one observation per match. Unlike match duration, towers destroyed is a team-specific statistic. Therefore, our second permutation test specifically examines whether missingness is associated with the number of towers destroyed by the Blue team.This approach reduces the dataset from 150,228 rows to 12,519 match-level observations while preserving matches with both recorded and missing values.

#### Missingness of `deathsat10` and match duration

- **Null Hypothesis (H₀):** The missingness of `deathsat10` is independent of match duration.
- **Alternative Hypothesis (H₁):** The missingness of `deathsat10` depends on match duration.
- **Test Statistic:** Absolute difference in mean match duration between matches with recorded and missing `deathsat10` values.
- **Significance Level (α):** 0.05
- **Number of Permutations:** 10,000
- **Test Type:** Two-sided permutation test.

Dependency on Game Length

<pre>Observed difference: 46.18790450736492
P-value: 9.999000099990002e-05
Number of matches: 12519
Unique match IDs: True
Missing values: deathsat10_missing    0
gamelength            0
towers                0
dtype: int64</pre>

{% for graph in site.static_files %}
{% if graph.path contains '/assets/PermutationTest_Match' and graph.extname == '.html' %}
<iframe src="{{ graph.path | relative_url }}" width="100%" height="580" style="border: 0;" loading="lazy" title="PermutationTest_Match"></iframe>
{% endif %}
{% endfor %}

Matches with recorded early-game statistics were on average **46.19 seconds longer** than matches missing them. None of the 10,000 permutations produced a difference that large (two-sided p ≈ 0.0001), so we **reject H₀**: the missingness of `deathsat10` depends on match duration.

The difference is small (under a minute in games of roughly 30 minutes). Since missingness is concentrated in a few leagues, it may reflect differences between leagues rather than any direct effect of game length; this test cannot separate the two. (In the histogram, the red dashed lines at ±46 seconds lie beyond the entire permutation distribution.)

#### Missingness of `deathsat10` and towers destroyed

- **H₀:** the missingness of `deathsat10` is independent of the number of towers the Blue team destroyed.
- **H₁:** the missingness of `deathsat10` depends on the number of towers destroyed.

<pre>Observed difference: -0.0020722096714278493
P-value: 0.9816018398160185</pre>

{% for graph in site.static_files %}
{% if graph.path contains '/assets/PermTest_TowersDestro' and graph.extname == '.html' %}
<iframe src="{{ graph.path | relative_url }}" width="100%" height="580" style="border: 0;" loading="lazy" title="PermTest_TowersDestro"></iframe>
{% endif %}
{% endfor %}

The observed difference in the mean number of towers destroyed by the Blue team between matches with recorded and missing `deathsat10` values is approximately −0.0021 towers. With a two-sided p-value of 0.9816, which exceeds our significance level of 0.05, we fail to reject the null hypothesis.

The observed difference lies near the center of the empirical permutation distribution. Therefore, we find no statistically significant evidence of an association between the missingness of `deathsat10` and the mean number of towers destroyed by the Blue team. However, this does not establish that the two variables are completely independent.

## Hypothesis Testing

### Hypothesis Test 1: Are early deaths associated with gold disadvantage?

We investigate whether players who experience more deaths within the first 10 minutes tend to have a greater gold disadvantage at 20 minutes.

- **Null Hypothesis (H₀):** There is no linear association between `deathsat10` and `golddiffat20` (β₁ = 0).
- **Alternative Hypothesis (H₁):** There is a negative linear association between `deathsat10` and `golddiffat20` (β₁ < 0).
- **Test Statistic:** The estimated regression slope divided by its game-clustered standard error.
- **Significance Level (α):** 0.05
- **Test Type:** One-sided regression t-test.

We selected simple linear regression because both variables are quantitative, and the regression slope allows us to estimate the direction and magnitude of their linear association. We use game-clustered standard errors because players within the same match are not independent. Their performances influence one another, and opposing players have related gold differences. Clustering by `gameid` accounts for within-match dependence when estimating statistical uncertainty.

<pre>Slope: -521.55
Clustered standard error: 7.21
Test statistic: -72.37
Degrees of freedom: 10594
R-squared: 0.0589
95% CI: [-535.6782265971586, -507.4258875189529]
One-sided p-value: &lt; 1e-300
Log p-value: -inf

Reject the null hypothesis.
There is evidence of a negative association between early deaths
and gold difference at 20 minutes.</pre>

{% for graph in site.static_files %}
{% if graph.path contains '/assets/BetweenEarlyDeathsand' and graph.extname == '.html' %}
<iframe src="{{ graph.path | relative_url }}" width="100%" height="580" style="border: 0;" loading="lazy" title="BetweenEarlyDeathsand"></iframe>
{% endif %}
{% endfor %}

**Results and Interpretation**

The estimated regression slope is −521.55, with a game-clustered standard error of 7.21, a 95% confidence interval of [−535.68, −507.43], and a test statistic of −72.37. Since the one-sided p-value is below 0.0001, we reject the null hypothesis at the 0.05 significance level. Each additional early death is associated with approximately 522 less gold relative to the player's opposing counterpart at 20 minutes. The fitted regression line illustrates this negative association. The observed means at five and six early deaths deviate from the fitted line, likely due in part to their small sample sizes of 12 and 4 observations, respectively. Although the relationship is statistically significant, the R² of 0.0589 indicates that early deaths alone explain only 5.89% of the variation in gold difference. This motivates our inclusion of additional gameplay statistics in our predictive model.

## Framing a Prediction Problem

In the previous sections, we found a statistically significant negative association between early deaths and gold difference at 20 minutes. Our exploratory analysis also suggests that this relationship may vary across player positions. Building on these findings, we investigate the following prediction problem:

- **Can we predict a player's gold difference at 20 minutes using gameplay information available within the first 10 minutes of a match?**

This is a **regression problem** because our response variable, `golddiffat20`, is numerical and represents the gold difference between a player and their opposing counterpart at 20 minutes. We selected this response variable because gold difference is an important indicator of a player's relative economic performance and ability to purchase items. Predicting this value allows us to investigate how early-game performance relates to later economic advantages or disadvantages.

|       |  **Feature** |     **Type** |                              **Description** |
| ----: | -----------: | -----------: | -------------------------------------------: |
| **0** |   deathsat10 | Quantitative | Number of deaths within the first 10 minutes |
| **1** | golddiffat10 | Quantitative |                Gold difference at 10 minutes |
| **2** |   csdiffat10 | Quantitative |         Creep score difference at 10 minutes |
| **3** |   xpdiffat10 | Quantitative |          Experience difference at 10 minutes |
| **4** |     position |      Nominal |              Player's assigned gameplay role |

|       | **deathsat10** | **golddiffat10** | **csdiffat10** | **xpdiffat10** | **position** | **golddiffat20** |
| ----: | -------------: | ---------------: | -------------: | -------------: | -----------: | ---------------: |
| **0** |            0.0 |             52.0 |            8.0 |          -44.0 |          Top |            168.0 |
| **1** |            0.0 |            485.0 |           -5.0 |          432.0 |       Jungle |            146.0 |
| **2** |            0.0 |            162.0 |            0.0 |           71.0 |          Mid |           -462.0 |
| **3** |            0.0 |            296.0 |          -12.0 |          265.0 |          ADC |          -1210.0 |
| **4** |            0.0 |            528.0 |            1.0 |         -587.0 |      Support |            414.0 |

### Time of Prediction

Our time of prediction is the 10-minute mark of a match. All selected predictive features are available by this point, including the player's position and early-game statistics. We exclude gameplay information recorded after 10 minutes from our predictive features to prevent data leakage. The response variable, `golddiffat20`, is observed at 20 minutes and is used only as the prediction target during model training and evaluation.

### Evaluation Metric

We selected Root Mean Squared Error (RMSE) as our primary evaluation metric because our response variable is continuous and measured in gold. RMSE penalizes larger prediction errors more heavily than Mean Absolute Error (MAE). This is important in League of Legends because substantially overestimating or underestimating a player's gold difference could misrepresent their economic advantage or disadvantage. Additionally, RMSE is expressed in the same units as our response variable, making model performance easier to interpret. We also report MAE and R² as supplementary evaluation metrics to assess the average absolute prediction error and the proportion of variation in gold difference explained by our model.

## Baseline Model

Our baseline is a **multiple linear regression** predicting `golddiffat20` from four features:

| **Feature**    | **Type**     | **Transformation** |
| -------------- | ------------ | ------------------ |
| `deathsat10`   | Quantitative | passthrough        |
| `golddiffat10` | Quantitative | passthrough        |
| `csdiffat10`   | Quantitative | passthrough        |
| `position`     | Nominal      | `OneHotEncoder`    |

Our baseline model uses four features: three quantitative, zero ordinal, and one nominal. The quantitative features are passed through without transformation, while `position` is transformed using OneHotEncoder because player positions do not have an inherent numerical ordering. We use Top as the reference category, resulting in four binary indicator columns for the remaining positions. All preprocessing and model training are implemented within a single sklearn Pipeline. We selected multiple linear regression as our baseline because it is interpretable and provides a simple reference point for evaluating more complex models in Step 7.

### Training and Testing Strategy

We use an 80/20 train-test split grouped by `gameid`, resulting in 84,760 training observations and 21,190 testing observations.

Because players within the same match are not independent, randomly splitting individual players could place related observations in both the training and testing sets. Grouping by match prevents this overlap and allows us to evaluate the model's ability to generalize to entirely unseen matches.

We also use three-fold grouped cross-validation on the training set to estimate generalization performance and establish a consistent evaluation framework for our final model.

<pre>Train: 84,760 players from 8,476 matches
Test:  21,190 players from 2,119 matches

Baseline linear regression
  Train RMSE: 1003.9   Train R^2: 0.5308
  Test  RMSE: 981.8   Test  R^2: 0.5422   Test MAE: 746.0
Predict-the-mean reference
  Test  RMSE: 1451.1   Test  R^2: 0.0000

The baseline&#x27;s test RMSE is 32.3% lower than predicting the mean.</pre>

<pre>Intercept (a Top player with all quantitative features at 0): 4.1</pre>

|       |                **feature** | **coefficient** |
| ----: | -------------------------: | --------------: |
| **0** |  position__position_Jungle |            0.17 |
| **1** |     position__position_Mid |           -0.82 |
| **2** |     position__position_ADC |           -0.57 |
| **3** | position__position_Support |            0.49 |
| **4** |   quantitative__deathsat10 |           -9.06 |
| **5** | quantitative__golddiffat10 |            1.75 |
| **6** |   quantitative__csdiffat10 |           11.09 |

{% for graph in site.static_files %}
{% if graph.path contains '/assets/BaselineModel' and graph.extname == '.html' %}
<iframe src="{{ graph.path | relative_url }}" width="100%" height="620" style="border: 0;" loading="lazy" title="BaselineModel"></iframe>
{% endif %}
{% endfor %}

The scatter plot compares predicted and actual gold differences for a random sample of 5,000 test observations. The dashed gold line represents perfect predictions, where predicted and actual values are equal. Points above the line represent underpredictions, while points below the line represent overpredictions. Although the observations generally follow the diagonal trend, their dispersion indicates that substantial prediction errors remain.

### Baseline Model Results and Interpretation

- **Predictive Performance:** The baseline model achieves a test RMSE of 981.8 gold and an MAE of 746.0 gold. Compared with the predict-the-mean model's RMSE of 1,451.1 gold, this represents a 32.3% reduction in prediction error as measured by RMSE.
- **Variance Explained:** The test R² of 0.5422 indicates that the model explains approximately 54.22% of the variation in gold difference on unseen matches.
- **Generalization:** The training RMSE of 1,003.9 gold, cross-validated RMSE of 1,003.9 gold, and test RMSE of 981.8 gold are relatively similar, suggesting limited evidence of overfitting.
- **Gold and CS Differences:** Holding other features constant, each additional gold of advantage at 10 minutes is associated with approximately 1.75 additional gold of predicted advantage at 20 minutes. Each additional unit of CS difference is associated with approximately 11.09 additional gold.
- **Early Deaths:** The coefficient for early deaths is −9.06, considerably smaller than the −521.55 slope observed in our hypothesis test. This suggests that much of the predictive information associated with early deaths may already be captured by gold and CS differences at 10 minutes.
- **Player Position:** Position-specific intercept differences are relatively small. However, our baseline model assumes that quantitative features have the same slopes across all positions, limiting its ability to capture role-specific relationships.

### Is Our Baseline Model Good?

Our baseline model provides a reasonable starting point because it substantially outperforms the predict-the-mean model and demonstrates consistent performance across training, validation, and testing data. However, an average absolute prediction error of approximately 746 gold remains substantial. The model also assumes linear relationships and excludes potentially informative features such as experience differences, champion matchups, and teammate performance. These limitations motivate the development of a more comprehensive final model in Step 7.

## Final Model

#### New Features and Why They Should Help

Our baseline model primarily captures a player's individual early-game performance. However, League of Legends is a team-based game in which economic performance also depends on teammates, opponents, champion matchups, and combat participation. To address these limitations, we introduce additional features that capture both individual and match-level information.

| **New Feature**        | **Definition**                                  | **Why It May Improve Predictions**                                                                                                                 |
| ---------------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `xpdiffat10`           | Experience difference at 10 minutes             | Experience determines champion levels and ability progression, which may influence subsequent economic performance.                                |
| `teammates_golddiff10` | Sum of the other four teammates' `golddiffat10` | Teammates with an economic advantage may provide better map control, objective control, and support for other players.                             |
| `champion`             | The player's selected champion                  | Champions have different strengths and abilities throughout a match, which may influence how an early gold advantage develops.                     |
| `opp_champion`         | The opposing player's champion                  | Champion matchups may influence whether an early economic advantage grows or shrinks.                                                              |
| `death_diff10`         | `deathsat10 - opp_deathsat10`                   | Since gold difference compares opposing players, accounting for both players' deaths provides additional context about their relative performance. |
| `takedowns10`          | `killsat10 + assistsat10`                       | Participation in successful fights may capture aspects of early-game performance beyond existing gold and CS differences.                          |

All additional features are available by the 10-minute mark, preserving our original time of prediction and preventing the use of future gameplay information. We use `TargetEncoder` to transform `champion` and `opp_champion` into numerical representations based on smoothed average target values. Cross-fitting is performed during training to reduce target leakage and overfitting. Quantitative features are standardized using `StandardScaler`, while `position` continues to be encoded using `OneHotEncoder`. All feature engineering, preprocessing, and model training are implemented within a single sklearn Pipeline.

#### Hyperparameters We Plan to Tune, and Why

We compare three modeling algorithms using GridSearchCV:

- **Ridge Regression**
  - `alpha`: Controls the strength of regularization, reducing the influence of potentially noisy features and limiting overfitting.
- **Random Forest Regressor**
  - `max_depth`: Controls the maximum depth of each decision tree, balancing model complexity and generalization.
  - `min_samples_leaf`: Controls the minimum number of observations required in each leaf, preventing predictions from relying on very small groups of observations.
- **Histogram Gradient Boosting Regressor**
  - `learning_rate`: Controls how much each successive tree contributes to the model's predictions.
  - `max_leaf_nodes`: Controls the complexity of individual trees and their ability to capture nonlinear relationships and feature interactions.
  - `min_samples_leaf`: Controls the minimum number of observations in each leaf, helping reduce overfitting.

#### Model Selection Strategy

Our selection criterion is the lowest cross-validated RMSE on the training dataset. We use three-fold grouped cross-validation with `gameid` as the grouping variable to ensure that players from the same match remain in the same fold. We retain the same training and testing datasets used in the baseline model to ensure a fair comparison of predictive performance. After selecting the best-performing algorithm and hyperparameters, we refit the final model on the entire training dataset before evaluating its performance on the held-out test matches.

#### Which feature groups help? (training data only)

Before the grid search, we add one feature group at a time to a simple Ridge model and compare cross-validated RMSE.

|                                | **CV RMSE** |
| -----------------------------: | ----------: |
| **10-minute stats + position** |     1003.96 |
|     **+ teammates' gold lead** |      981.94 |
|         **+ champion matchup** |      987.41 |
|           **+ fight features** |     1003.89 |
|           **all new features** |      964.29 |

<pre>Final model: HistGradientBoostingRegressor (final)
Best settings: {&#x27;model__learning_rate&#x27;: 0.05, &#x27;model__max_leaf_nodes&#x27;: 15, &#x27;model__min_samples_leaf&#x27;: 50}</pre>

|                                   | **best CV RMSE** |
| --------------------------------: | ---------------: |
|                     **algorithm** |                  |
| **HistGradientBoostingRegressor** |           958.59 |
|                         **Ridge** |           964.29 |
|         **RandomForestRegressor** |           967.00 |

<pre>Test RMSE reduction vs. baseline: 48.0 gold (4.89%)</pre>

|                                           | **CV RMSE** | **Test RMSE** | **Test MAE** | **Test R^2** |
| ----------------------------------------: | ----------: | ------------: | -----------: | -----------: |
|                                 **Model** |             |               |              |              |
|            **Baseline Linear Regression** |     1003.96 |        981.78 |       746.04 |         0.54 |
| **HistGradientBoostingRegressor (final)** |      958.60 |        933.74 |       709.51 |         0.59 |

{% for graph in site.static_files %}
{% if graph.path contains '/assets/TestRMSE' and graph.extname == '.html' %}
<iframe src="{{ graph.path | relative_url }}" width="100%" height="580" style="border: 0;" loading="lazy" title="TestRMSE"></iframe>
{% endif %}
{% endfor %}

**Final Model.** Our final model is a **Histogram Gradient Boosting Regressor** with `learning_rate` of 0.05, `max_leaf_nodes` of 15, and `min_samples_leaf` of 50, using 300 boosting iterations. It achieved the lowest cross-validated RMSE in a grid search with three folds grouped by `gameid` and was subsequently refitted on the entire training dataset.

| **Model**                           | **CV RMSE** | **Test RMSE** | **Test MAE** | **Test R²** |
| ----------------------------------- | ----------: | ------------: | -----------: | ----------: |
| Baseline linear regression          |     1,003.9 |         981.8 |        746.0 |        0.54 |
| Histogram gradient boosting (final) |       958.5 |         933.7 |        709.5 |        0.59 |

**Improvement Over the Baseline.** Test RMSE decreased by **48.0 gold (4.9%)**, while MAE decreased by approximately 36.5 gold. Test R² increased from 0.54 to 0.59. Additionally, RMSE decreased across all five player positions by approximately 35 to 68 gold, indicating that the improvement was not limited to a single role.

**Which Features Helped?** We evaluated each additional feature group independently using Ridge regression and three-fold grouped cross-validation on the training dataset. The reference feature set includes the original baseline features and `xpdiffat10`.

| **Features**               | **CV RMSE** | **Change** |
| -------------------------- | ----------: | ---------: |
| 10-minute stats + position |     1,003.9 |          — |
| + teammates' gold lead     |       981.9 |      −22.0 |
| + champion matchup         |       987.3 |      −16.6 |
| + fight features           |     1,003.9 |       −0.1 |
| All new features           |       964.2 |      −39.7 |

- **Teammates' gold lead** produced the largest individual improvement. This supports the idea that a player's subsequent economic performance depends partly on the performance of their teammates.
- **Champion matchup** also improved predictive performance, consistent with champions having different strengths at different stages of a match.
- **Death difference and takedowns** provided minimal improvement when added independently, potentially because existing gold differences already capture much of the information associated with early fights.

**Features Versus Algorithm.** The results suggest that most of the improvement comes from incorporating additional predictive information. With all new features, Ridge regression achieved a CV RMSE of 964.2, histogram gradient boosting achieved 958.5, and random forest achieved 967.5. The relatively small differences between algorithms suggest that feature engineering contributed more to predictive performance than algorithm selection alone.

**Limitations.** The selected `learning_rate` was the largest value tested, while `min_samples_leaf` was the smallest, suggesting that a wider hyperparameter search may yield further improvements.

Although our outer cross-validation is grouped by match, the internal cross-fitting performed by `TargetEncoder` is not explicitly grouped by `gameid`. Additionally, earlier versions of our final model were evaluated on the same test dataset, limiting its independence as a final evaluation dataset.

Despite the improvement, the final model still has an MAE of 709.5 gold and an RMSE of 933.7 gold. Gameplay events occurring after the 10-minute mark remain unknown at the time of prediction, limiting our ability to predict subsequent economic performance.

## Fairness Analysis

### Fairness Question

**Does our final model predict gold difference equally well for ADC and Support players?**

We first examine the final model's predictive performance across all five player positions before conducting a formal permutation test comparing ADC and Support players.

**Groups:**

- Group X: ADC players
- Group Y: Support players

We selected these groups because our exploratory analysis suggests that early deaths have a stronger association with gold disadvantage for ADC players than for Support players. Additionally, both groups contain 4,238 test observations across 2,119 matches, providing equally sized groups for comparison.

**Evaluation Metric: R²**

We selected R² because the variability of gold difference differs substantially across player positions. Although RMSE measures prediction error in gold, positions with larger gold fluctuations may naturally have higher RMSE values.

R² accounts for the variability of the response variable within each group, allowing us to compare the proportion of variation explained by our model across positions.

<pre>Final model: HistGradientBoostingRegressor (final)</pre>

|              | **n_players** | **RMSE** | **MAE** | **R^2** | **std of actual golddiffat20** |
| -----------: | ------------: | -------: | ------: | ------: | -----------------------------: |
| **position** |               |          |         |         |                                |
|      **Top** |          4238 |  1028.66 |  801.64 |    0.61 |                        1650.17 |
|   **Jungle** |          4238 |   917.05 |  716.68 |    0.56 |                        1384.63 |
|      **Mid** |          4238 |   950.76 |  738.95 |    0.54 |                        1396.36 |
|      **ADC** |          4238 |  1121.67 |  870.89 |    0.59 |                        1760.95 |
|  **Support** |          4238 |   546.02 |  419.37 |    0.65 |                         916.37 |

{% for graph in site.static_files %}
{% if graph.path contains '/assets/FinalModel' and graph.extname == '.html' %}
<iframe src="{{ graph.path | relative_url }}" width="100%" height="530" style="border: 0;" loading="lazy" title="FinalModel"></iframe>
{% endif %}
{% endfor %}

### Permutation Test

- **Null Hypothesis (H₀):** The paired ADC and Support observations are exchangeable with respect to their actual gold differences and prediction errors within matches, implying no systematic difference in model performance as measured by R².
- **Alternative Hypothesis (H₁):** The model exhibits a difference in R² between ADC and Support players.
- **Test Statistic:** Absolute difference in R² between ADC and Support players.
- **Significance Level (α):** 0.05
- **Number of Permutations:** 10,000
- **Test Type:** Two-sided, match-level permutation test.

Because players within the same match are not independent, we perform permutations at the match level. For each permutation, we randomly decide whether to swap the ADC and Support labels within each match, keeping both opposing players of each position together.

The actual gold differences and model predictions remain unchanged throughout the permutation test. We use only predictions from our fitted final model and do not retrain the model during permutations.

<pre>Number of matches: 2,119
ADC R²: 0.5942
Support R²: 0.6449
Observed R² gap: 0.0507
P-value: 0.0289
Reject the null hypothesis.</pre>

{% for graph in site.static_files %}
{% if graph.path contains '/assets/FairnessPermutation' and graph.extname == '.html' %}
<iframe src="{{ graph.path | relative_url }}" width="100%" height="580" style="border: 0;" loading="lazy" title="FairnessPermutation"></iframe>
{% endif %}
{% endfor %}

### Interpreting the Fairness Results

- **By Position:** RMSE is highest for **ADC (1,122 gold)** and **Top (1,029 gold)** and lowest for **Support (546 gold)**. These differences partly reflect the underlying variability of gold differences across positions, so RMSE alone does not fully describe relative model performance.
- **R²:** Support has the highest R² (0.65), followed by Top (0.61), ADC (0.59), Jungle (0.56), and Mid (0.54).
- **Permutation Test:** R² is **0.5942 for ADC** and **0.6449 for Support**, resulting in an absolute difference of **0.0507**. After performing 10,000 match-level permutations, we obtained a p-value of **0.0289**. Since this is below our significance level of 0.05, we **reject H₀**. Under our permutation assumptions, there is statistically significant evidence of a performance disparity between ADC and Support players.
- **Practical Meaning:** The model explains approximately 5.07 percentage points less variation in gold difference for ADC players than for Support players. ADC also has approximately twice the RMSE of Support, although this is partly attributable to greater variability in ADC gold differences.
- **Limitations:** Our formal fairness analysis compares only one evaluation metric across two positions. Although Mid has the lowest observed R², we did not formally test its performance. Our permutation procedure preserves match structure but assumes that ADC and Support observation blocks are exchangeable under the null hypothesis. Their different gameplay responsibilities and gold distributions may limit this assumption. Additionally, a statistically significant performance gap does not establish its underlying cause.

## Summary

- **Early Deaths and Gold:** Each additional death within the first 10 minutes is associated with approximately **522 less gold** relative to the player's opposing counterpart at 20 minutes. However, early deaths alone explain only **5.89%** of the variation in gold difference, suggesting that additional gameplay statistics are important for prediction.
- **Player Position:** Our exploratory analysis suggests that the relationship between early deaths and gold difference may vary across positions. ADC and Top exhibit larger gold disadvantages associated with early deaths, while Support exhibits a smaller disadvantage. These patterns highlight the importance of considering player position when analyzing economic performance.
- **Missingness:** Approximately **15% of matches** lack 10-minute statistics, with nearly all missing observations concentrated in four leagues. Our permutation tests identified a statistically significant association between missingness and match duration, but no statistically significant association with the number of towers destroyed by the Blue team. These findings are consistent with MAR, although NMAR cannot be conclusively ruled out.
- **Prediction:** Our final Histogram Gradient Boosting Regressor reduced test RMSE from **981.8 to 933.7 gold**, representing a **4.9% improvement** over the baseline. The final model explains approximately **59%** of the variation in gold difference, compared with 54% for the baseline. Feature ablation results suggest that teammate performance and champion matchups were particularly valuable additions.
- **Fairness:** The final model achieves a lower R² for ADC players (0.5942) than for Support players (0.6449). Our match-level permutation test yielded a p-value of **0.0289**, providing statistically significant evidence of a performance disparity under our permutation assumptions.

Overall, our findings demonstrate that early deaths are negatively associated with subsequent gold differences, but individual performance alone does not fully explain a player's economic outcome. Incorporating teammate performance, champion matchups, and additional early-game statistics improves predictive performance, although differences in model performance across positions remain.