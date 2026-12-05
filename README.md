# Who Really Carries? Role Carry Rates in Pro League of Legends

**Name:** James Mulyono

## Introduction
In the hit game League of Legends, five players on each team take on fixed roles which are top, jungle, mid, bot (also known as ADC) and support. They are separated into three lanes and a jungle area in which they will spend most of the game going against another player of the same role to gain more objectives and a lead in terms of gold. Teams will then pour resources into whichever player they expect to be a carry, a term essentially meaning the player who will lead or dominate the game. This project asks **which role carries their team most often?** With the definition of a team's carry being determined as the player who deals the highest share of the team's damage. 

This matters to players, coaches, and analysts because it shows or determines how a team should actually allocate their resources which make up strategies and also question whether the common belief that the bot laner (ADC) is the main carry will hold up.

To conduct this investigation, I used Oracle's Elixir's 2022 professional match data which contains 150,228 rows and covers 12,519 professional games. Each game is made up of 12 rows with one row each for the 10 players and two additional rows that summarize each team. I specifically chose to use one year of data because the game shifts dramatically every year through different updates and new metas which would make it difficult to compare carry rates across seasons.


**Relevant columns:**

- `position`: the role played (top, jng, mid, bot, sup)
- `damageshare`: the player's share of their team's damage to champions
- `earnedgoldshare`: the player's share of their team's earned gold
- `gameid` and `side`: used to group the players on their team in one game
- `result`: whether the team won
- `league`: the league the game was played in

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

The following are the data cleaning steps I took for this investigation:

**Dropped the team summary rows:**
Each game has 10 player rows and 2 rows of team totals (`position == 'team'`). Keeping both would double count, and my question is about individual roles, so I removed the 25,038 team rows and kept 125,190 player rows.

**Fixed column types:** `playoffs` and `result` were stored as 0/1 integers, so I converted them to booleans.

**Created `is_carry`:** 
A player is the carry if they have the highest `damageshare` on their team in that game. Each team therefore has exactly one carry per game. Only 10 player rows had no `damageshare`, so they were excluded from the analysis.

| gameid                | league   | side   | position   | result   |   damageshare |   earnedgoldshare | is_carry   |
|:----------------------|:---------|:-------|:-----------|:---------|--------------:|------------------:|:-----------|
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | top        | False    |         0.279 |             0.254 | True       |
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | jng        | False    |         0.208 |             0.19  | False      |
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | mid        | False    |         0.252 |             0.211 | False      |
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | bot        | False    |         0.196 |             0.242 | False      |
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | sup        | False    |         0.065 |             0.103 | False      |

### Univariate Analysis

<iframe
  src="assets/damage-share-by-role-hist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

<iframe
  src="assets/damage-share-hist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Damage share ranges from 0.011 to 0.700 with a median of 0.198, and half of all players fall between 0.122 and 0.268. The distribution is only slightly right-skewed (skew of 0.286), but it has a small separate bump near 0.07, which comes from supports, as they have by far the lowest average share at 0.083. Bot (0.267) and mid (0.261) have the highest and almost identical averages, which matches how close the two roles are in carry rate.

| position | mean  | median | std   |
|:---------|------:|-------:|------:|
| top      | 0.235 | 0.230  | 0.069 |
| jng      | 0.155 | 0.146  | 0.057 |
| mid      | 0.261 | 0.256  | 0.073 |
| bot      | 0.267 | 0.262  | 0.075 |
| sup      | 0.083 | 0.075  | 0.037 |

Splitting the distribution by role confirms that the small bump near 0.07 is made up of supports, while the main hump comes from the four damage-dealing roles.

### Bivariate Analysis

<iframe
  src="assets/carry-rate-by-role.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Bot is its team's top damage dealer in 38.2% of games, mid in 34.5%, top in 23.0%, jungle in 4.0% and support in 0.4%.

### Interesting Aggregates

Carry rate by league and role, for the six biggest leagues:

| league |   top |   jng |   mid |   bot |   sup |
|:-------|------:|------:|------:|------:|------:|
| LCK    | 0.259 | 0.013 | 0.323 | 0.400 | 0.004 |
| LCSA   | 0.206 | 0.037 | 0.380 | 0.375 | 0.002 |
| LDL    | 0.249 | 0.029 | 0.312 | 0.408 | 0.002 |
| LPL    | 0.253 | 0.015 | 0.302 | 0.428 | 0.002 |
| PGC    | 0.219 | 0.078 | 0.356 | 0.340 | 0.006 |
| UPL    | 0.238 | 0.088 | 0.309 | 0.346 | 0.020 |

Bot leads in most leagues, but mid is level with or ahead of bot in LCSA and PGC, so the pattern is not identical everywhere.

Carry rate by role in losses (False) and wins (True):

| result |   top |   jng |   mid |   bot |   sup |
|:-------|------:|------:|------:|------:|------:|
| False  | 0.244 | 0.040 | 0.354 | 0.359 | 0.005 |
| True   | 0.216 | 0.041 | 0.335 | 0.405 | 0.003 |

In losses, bot and mid carry almost equally often (35.9% vs 35.4%), but in wins bot pulls clearly ahead at 40.5% while mid drops to 33.5%. Top also carries more often in losses than in wins. This suggests that winning teams tend to be the ones whose bot laner ends up dealing the most damage.

## Assessment of Missingness

**NMAR:** I believe that `ban5` and the other ban columns (`ban1`, `ban2`, `ban3` and `ban4`) are plausibly NMAR. This is because a team can leave any of its bans empty on purpose, and as such the reason a ban is missing is the team's own decision not to ban anyone. This decision is not recorded in any of the columns, which is why the missingness cannot be explained by the data we have. If the dataset included a column recording whether a team chose to skip a ban or ran out of time, or the draft rules for each tournament, then the missingness would depend on an observed column, which would make it MAR instead.

**Missingness dependency:** I analyzed `goldat25` (gold at 25 minutes), which is missing for 20.4% of player rows, and ran permutation tests to see which columns its missingness depends on. For `gamelength` the test statistic was the absolute difference in mean game length, while for `league` and `side` the test statistic was the TVD.

1. It depends on `gamelength`: games with missing values were about 218 seconds shorter on average (p < 0.001). This follows from how the data is generated, as a game that ends before 25 minutes never has a gold at 25 value to record.
2. It depends on `league` (TVD 0.735, p < 0.001): some leagues do not record timeline stats.
3. It does not depend on `side` (TVD 0, p = 1.0). A TVD of exactly 0 comes from how the data is recorded, as `goldat25` is missing for an entire game rather than for individual teams, so whenever it is missing for the Blue team it is also missing for the Red team.

These two dependencies overlap to some extent, since the leagues without timeline data also tend to play slightly shorter games. Most importantly, the missingness is explained by columns that are observed (`league` and `gamelength`), which means that it is **MAR** rather than MCAR. This missingness does not affect my main question, as my definition of a carry relies on `damageshare`, which is missing for only 10 player rows, rather than on any of the timeline columns such as `goldat25`.

<iframe
  src="assets/missingness-gamelength.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Every game that ended before the 25 minute mark is missing `goldat25`, which creates the spike just to the left of the dashed line, since those games never had a gold at 25 value to record. However, a large share of games that lasted longer than 25 minutes are still missing it, and these come from leagues that do not record timeline stats, which is why the missingness depends on both `gamelength` and `league`.

## Hypothesis Testing

**Null hypothesis:** every role is the top damage dealer on its team equally often (20% each).

**Alternative hypothesis:** at least one role carries at a different rate than the others.

**Test statistic:** total variation distance (TVD) between the observed carry rates and 20% each.

**Significance level:** 0.05.

For this test I used the `position` and `is_carry` columns, computing the proportion of team-games in which each role was the carry. Each team has exactly one carry per game and there are five roles, so under the null each team's carry is equally likely to be any of the five. I simulated this 5,000 times. I chose TVD because I am comparing two categorical distributions, the observed carry rates and 20% each, and TVD measures the overall distance between them. I used a significance level of 0.05 as it is the standard threshold and there was no reason to be more or less strict for this question.

The observed TVD was 0.356, and no simulated TVD exceeded about 0.015, so p < 0.0002. I reject the null at the 0.05 level, as the data are not consistent with all roles carrying equally often.

<iframe
  src="assets/hypothesis-test-tvd.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Since rejecting equal carry rates mainly shows that supports and junglers rarely carry, the more interesting comparison for my question is between bot and mid. As a follow-up, bot (38.2%) carries more often than mid (34.5%), a difference of 0.037 that was also very unlikely under chance (permutation test, p < 0.0002). With about 25,000 team-games, even small gaps give small p-values, so the size of the gap matters more than the p-value alone. "Carry" is a definition I chose, and it is partly built into the roles, since supports almost never deal the most damage.

## Framing a Prediction Problem

I predict a player's **role** (`position`: top, jungle, mid, bot or support) from their post-game stats. This is a **multiclass classification** problem with five classes. The roles contribute very differently (damage, gold, farming and vision), so a model that can recover role from stats shows how distinct those contributions are.

**Metric:** accuracy. The classes are balanced, with about 25,000 players per role, so accuracy isn't misleading, and I chose it over F1-score because no single role matters more than the others and every mistake has the same negative effect. Macro F1 is only used as a way to check or guarantee the results.

**Time of prediction:** the model is used after a game ends, so every end-of-game stat is available. I leave out `playername` and `champion`, which would give the role away directly. The model uses 125,170 player rows from leagues with complete stats, split 75/25 into training and test sets.

## Baseline Model

My baseline is a logistic regression in a single scikit-learn `Pipeline`. It uses three features: `damageshare` and `earnedgoldshare` (both **quantitative**, standardized with `StandardScaler`) and `side` (**nominal**, one-hot encoded). That is 2 quantitative, 0 ordinal and 1 nominal feature.

It reaches **58.4% test accuracy** (macro F1 0.568), compared with 20% for random guessing. Train accuracy is about the same (58.1%), so it is not overfitting. I don't consider it good: damage and gold shares separate supports from the other roles, but top, mid, bot and jungle overlap heavily on those two stats.

## Final Model

My final model is a **random forest classifier** in a single `Pipeline`. On top of the baseline features I added features based on how each role plays: **kill participation** and **KDA ratio** (supports and junglers join many fights without getting the kills), **damage per gold** (how efficiently a role turns gold into damage) and **vision score per CS** (supports ward heavily and farm little). I also added CS per minute, vision score per minute, wards per minute, damage per minute and gold per minute, which separate jungle and support sharply.

I switched from logistic regression to a random forest because the differences between roles are not linear. For example, a very high vision score almost always means "support" on its own, which a tree can learn with a single split, whereas a linear model has to weigh it against every other feature. I tuned `max_depth` (6, 12 or no limit), which controls how complex each tree can become and therefore how much it can overfit, and `n_estimators` (50 or 150), which is the number of trees averaged together, so more trees lead to more stable predictions. I used `GridSearchCV` with 3-fold cross-validation on the training set only, so that the test set was never used to choose the model. The best combination was no depth limit with 150 trees. The final model reaches about **71.7% test accuracy**, compared with the baseline's **58.4%** on the same test split, an improvement of roughly 13 percentage points. Further improvements could come from early-game stats such as CS difference at 10 minutes, which may help separate top, mid and bot, since those lanes play out differently early on.

The confusion matrix shows that supports (97% recall) and junglers (94%) are identified almost perfectly, but top, mid and bot are often confused with each other (50-62% recall), since those three roles overlap heavily in damage, gold and farming.

## Fairness Analysis

I checked whether the final model performs differently for players in the **LCK** (Group X) than for players in all other leagues (Group Y), using **accuracy** as the metric.

I chose the LCK because it is widely considered the strongest league, and its players may play their roles in a more standardized way, which could make roles easier or harder to recognize from stats.

**Null hypothesis:** the model is fair, as its accuracy is the same for LCK and other leagues, and any difference is due to random chance.

**Alternative hypothesis:** the model is unfair, as its accuracy differs between the two groups.

**Test statistic:** the absolute difference in accuracy between LCK and other leagues.

**Significance level:** 0.05.

To run the test, I kept my final model's predictions on the test set fixed and shuffled the LCK / non-LCK labels 5,000 times, recalculating the difference in accuracy each time.

<iframe
  src="assets/fairness-perm.html"  
  width="800"
  height="600"
  frameborder="0"
></iframe>

Only about 2% of the shuffled accuracy gaps were as large as the observed gap of 0.033 (red line), which gives the p-value of 0.021.

The model was 74.9% accurate for LCK players and 71.6% for all others, a difference of 3.3 points. The permutation test gave **p = 0.021**, so I reject the null at the 0.05 level, which suggests that the model is somewhat more accurate for LCK players rather than less. The LCK group is small (1,147 test players), so this is modest evidence.
