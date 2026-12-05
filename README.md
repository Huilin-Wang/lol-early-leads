# How Much Do Early Leads Decide Pro League of Legends Games?

By Huilin Wang

---

## Introduction

In professional League of Legends, commentators often say a game is "decided" once one team gets ahead early. This project asks: **how much do early-game advantages, in the first 15 minutes, determine who wins a professional game?** The answer tells coaches and fans how much a 15-minute deficit really matters, and how often a team that is behind can still come back.

The data come from [Oracle's Elixir](https://oracleselixir.com/) and cover 2022 professional games from 55 leagues. The raw dataset has **150,228 rows** and 165 columns. Each of the **12,519 games** appears in 12 rows: one per player (10) and one team-level summary per side (2). We work only with the team-level rows. The columns most relevant to our question are:

| Column | Description |
|:---|:---|
| `gameid` | Unique identifier of a game |
| `league` | League the game was played in (e.g. LCK, LPL, LEC) |
| `side` | Blue or Red side of the map |
| `result` | Whether the team won the game |
| `firstblood` | Whether the team got the first kill of the game |
| `firstdragon` | Whether the team killed the first dragon |
| `firstherald` | Whether the team killed the first Rift Herald |
| `golddiffat15` | The team's gold minus the opponent's gold at 15 minutes |
| `xpdiffat15` | The team's experience minus the opponent's at 15 minutes |
| `csdiffat15` | The team's creep score minus the opponent's at 15 minutes |
| `killsat15`, `deathsat15` | The team's kills and deaths at 15 minutes |
| `gamelength` | Length of the game in seconds |

---

## Data Cleaning and Exploratory Data Analysis

**Cleaning.** We kept only the two team-level rows per game (`position == 'team'`), because player rows describe individuals and would count each game ten more times. We kept the columns above and converted the 0/1 columns (`result`, `firstblood`, `firstdragon`, `firstherald`, `playoffs`) to booleans, keeping missing values as missing. We converted `gamelength` from seconds to minutes and checked that every game has exactly one Blue and one Red row. We did **not** drop games with missing 15-minute data at this stage, since we study that missingness in the next section.

The two rows of a game are mirror images: one team's gold difference is the negative of the other's, and exactly one team wins. To avoid counting a game twice, every analysis below uses **one row per game** (either the Blue side or the team that is ahead).

| gameid                | league   | side   | result   | firstblood   | firstdragon   |   golddiffat15 |   xpdiffat15 |   gamelength_min |
|:----------------------|:---------|:-------|:---------|:-------------|:--------------|---------------:|-------------:|-----------------:|
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | False    | True         | False         |            107 |        -1617 |             28.6 |
| ESPORTSTMNT01_2690210 | LCKC     | Red    | True     | False        | True          |           -107 |         1617 |             28.6 |
| ESPORTSTMNT01_2690219 | LCKC     | Blue   | False    | False        | False         |          -1763 |         -906 |             35.2 |
| ESPORTSTMNT01_2690219 | LCKC     | Red    | True     | True         | True          |           1763 |          906 |             35.2 |
| 8401-8401_game_1      | LPL      | Blue   | True     | False        | False         |            nan |          nan |             22.8 |

**Univariate analysis.** For each game we took the team that was ahead in gold at 15 minutes. Most leads are small: the median lead is about 2,000 gold, and the distribution is strongly right-skewed with a long tail of games that are already lopsided at 15 minutes.

<iframe src="assets/lead-size.html" width="600" height="440" frameborder="0"></iframe>

**Bivariate analysis.** The win rate of the leading team rises steadily with the size of its lead. A lead under 500 gold is barely better than a coin flip (55%), a 2,000 to 2,500 gold lead wins about 76% of the time, and teams ahead by more than 5,000 gold win 97% of their games.

<iframe src="assets/leader-win-rate.html" width="600" height="440" frameborder="0"></iframe>

**Interesting aggregates.** Grouping games by league shows that the Blue side wins slightly more often in most leagues, and that the 15-minute data are missing for entire leagues (shown for the 8 leagues with the most games).

| League   |   Games |   Blue win rate |   Share missing 15-min data |
|:---------|--------:|----------------:|----------------------------:|
| LDL      |     939 |           0.531 |                           1 |
| LPL      |     786 |           0.55  |                           1 |
| PGC      |     563 |           0.536 |                           0 |
| LCSA     |     540 |           0.515 |                           0 |
| LCK      |     467 |           0.507 |                           0 |
| UPL      |     403 |           0.551 |                           0 |
| LCKC     |     395 |           0.506 |                           0 |
| VCS      |     325 |           0.495 |                           0 |

---

## Assessment of Missingness

**NMAR analysis.** We do not believe the missingness of the 15-minute columns (such as `golddiffat15`) is NMAR. Whether these values are missing does not depend on the gold difference itself; it depends on where the game was played. Oracle's Elixir cannot collect minute-by-minute data for games on Chinese servers, so whole leagues (LPL, LDL, DCup, ASCI) are missing. The columns that we believe could be NMAR are the ban columns (`ban1` to `ban5`). Outside the Chinese leagues, 242 team rows are missing a ban, spread over 46 leagues, and most of them are missing just one of the five. A ban is most likely missing because the team did not ban a champion in that slot (it ran out of time or lost the ban as a penalty), so whether the value is missing depends on the value itself: there is no champion to record. A draft log that records each ban slot as "no ban" together with the reason (timeout or penalty) would explain this missingness and make it MAR.

**Missingness dependency.** Using one row per game (Blue side), 1,888 of 12,519 games are missing `golddiffat15`. We ran two permutation tests at a significance level of 0.05, shuffling the "is missing" indicator 1,000 times.

- **League (depends).** Test statistic: the total variation distance (TVD) between the league distributions of missing and non-missing games. The observed TVD is 0.99 and no shuffled TVD came close (p-value = 0.0), so the missingness of `golddiffat15` **depends on `league`**.

<iframe src="assets/missing-by-league.html" width="600" height="440" frameborder="0"></iframe>

- **Result (does not depend).** Test statistic: the absolute difference in Blue win rate between missing (53.6%) and non-missing (52.3%) games. The observed difference is 0.013, and the p-value is 0.26, so we fail to reject the null hypothesis: the missingness **does not appear to depend on `result`**. This matters for our model: dropping the games without 15-minute data does not appear to change the win/loss balance.

<iframe src="assets/missing-result-perm.html" width="600" height="440" frameborder="0"></iframe>

---

## Hypothesis Testing

We tested whether getting first blood, the very first kill of the game, is associated with winning.

- **Null hypothesis:** The team that gets first blood wins with probability 0.5.
- **Alternative hypothesis:** The team that gets first blood wins with probability greater than 0.5.
- **Test statistic:** The win rate of the first-blood team, using one row per game (12,498 games). We use one row per game because the first-blood team's win rate and the other team's win rate always add up to 1, so using both rows would double count every game and break the independence that the test assumes.
- **Significance level:** 0.05.

We simulated the test statistic 100,000 times under the null hypothesis (`np.random.binomial(n, 0.5) / n`). The observed win rate of first-blood teams is **0.610**, and the largest simulated value was only 0.521, so the **p-value is below 0.00001**. We reject the null hypothesis. The data suggest that teams that get first blood win more often than chance would predict. Because this is observational data, we cannot conclude that first blood *causes* teams to win; teams that get first blood may simply be stronger.

<iframe src="assets/hypothesis-test.html" width="600" height="440" frameborder="0"></iframe>

---

## Framing a Prediction Problem

We predict **whether the Blue side wins** a game (`result`), which is a **binary classification** problem. This is the outcome our question is about: if 15-minute information predicts the winner well, early leads largely decide games.

The **time of prediction** is the 15-minute mark. At that point we know in-game statistics up to 15 minutes (gold, experience and creep score differences, kills, first objectives) and information from before the game, but not end-of-game statistics such as total kills or game length, so we never use those. We use one row per game (the Blue side) so that the two mirrored rows of a game cannot end up on both sides of the train/test split.

We evaluate with **accuracy** rather than precision, recall or the F1-score. The classes are nearly balanced (Blue wins about 52% of games), and wrongly predicting a win is exactly as costly as wrongly predicting a loss. Precision, recall and F1 all treat one class as the "positive" class and are most useful when classes are imbalanced or one kind of error matters more; neither is the case here, and which side counts as positive is arbitrary. We still report the F1-score for reference.

---

## Baseline Model

The baseline is a logistic regression in a single sklearn `Pipeline` with two features:

- `golddiffat15`: **quantitative**, used as-is.
- `firstdragon`: **nominal**, one-hot encoded.

There are no ordinal features. We split the 10,631 games with 15-minute data into 75% training and 25% test sets. On the unseen test set, the baseline reaches an **accuracy of 0.748** (F1 = 0.756), compared to 0.507 for always predicting the majority class.

We think this is a good baseline: with only two pieces of information it is right about three out of four times, which already shows how much the 15-minute gold difference reveals. However, it ignores other parts of the early game (experience, kills, other objectives) and each team's overall strength, so there is room to improve.

---

## Final Model

We added the following features, each chosen based on how games are played:

- `xpdiffat15` and `csdiffat15`: experience and creep score differences. Gold alone misses champion levels and lane farm, which decide how strong a team will be in mid-game fights.
- `firstherald`: whether the team took the first Rift Herald, which helps destroy towers and convert an early lead.
- **`kd15` (engineered)**: kills minus deaths at 15 minutes, computed inside the pipeline. It captures whether a lead came from winning fights, which also costs the opponent time on the map.
- **`wr_diff` (engineered)**: Blue's win rate in all of its earlier 2022 games minus Red's, computed inside the pipeline from each team's prior win rate. The prior win rates only use games played before the current one, so they are known before the game starts (no leakage). A stronger team is more likely to come back from a small deficit, which in-game statistics alone cannot show.

We used a **random forest classifier**, which can capture non-linear effects and interactions, such as a lead mattering more for the stronger team. All feature engineering and the model are in a single sklearn `Pipeline`. We tuned `max_depth` (4, 6, 8, None), which controls how complex each tree is, and `n_estimators` (100, 300), the number of trees, with 5-fold cross-validation (`GridSearchCV`) on the training set only. The best hyperparameters were **`max_depth = 6`** and **`n_estimators = 300`**; limiting the depth keeps the trees from overfitting to noise. The selected model was then refit on the whole training set.

Using the same train/test split as the baseline, the final model reaches a **test accuracy of 0.754** (F1 = 0.760), compared to 0.748 for the baseline. The improvement is real but small, which is itself an answer to our question: most of what is knowable at 15 minutes is already captured by the gold difference.

---

## Fairness Analysis

We asked whether the final model performs worse for games in the **major leagues** (LCK, LEC, LCS; Group X, 246 test games) than for **all other leagues** (Group Y, 2,412 test games). The LPL could not be included because it has no 15-minute data. We used **accuracy** as the metric.

- **Null hypothesis:** The model is fair. Its accuracy is the same for both groups, and any difference is due to random chance.
- **Alternative hypothesis:** The model is less accurate for games in the major leagues.
- **Test statistic:** Accuracy (other leagues) minus accuracy (major leagues).
- **Significance level:** 0.05.

The model's accuracy is 0.744 for major leagues and 0.755 for other leagues, an observed difference of 0.011. Shuffling the group labels 1,000 times and recomputing the difference with the same fitted model gave a **p-value of 0.38**, so we fail to reject the null hypothesis. We do not find evidence that the model performs worse for the major leagues.

<iframe src="assets/fairness-perm.html" width="600" height="440" frameborder="0"></iframe>
