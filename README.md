# Who Really Carries? Role Carry Rates in Pro League of Legends

**Name:** James Mulyono

## Introduction

In professional League of Legends, five players on each team take on fixed roles: top, jungle, mid, bot (the ADC) and support. Teams pour resources into whichever player they expect to "carry". This project asks: **which role carries their team most often?** I define a team's carry in a game as the player who deals the highest share of the team's damage.

This matters to players, coaches and analysts because it shows how teams actually allocate resources, and whether the common belief that the bot laner (ADC) is the main carry holds up in the data.

I used Oracle's Elixir's 2022 professional match data, which has **150,228 rows** covering **12,519 games**. Each game has 12 rows: one per player and two team-summary rows.

**Relevant columns:**

- `position`: the role played (top, jng, mid, bot, sup)
- `damageshare`: the player's share of their team's damage to champions
- `earnedgoldshare`: the player's share of their team's earned gold
- `gameid` and `side`: used to group the players on one team in one game
- `result`: whether the team won
- `league`: the league the game was played in

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

- **Dropped the team-summary rows.** Each game has 10 player rows and 2 rows of team totals (`position == 'team'`). Keeping both would double count, and my question is about individual roles, so I removed the 25,038 team rows and kept 125,190 player rows.
- **Fixed column types.** `playoffs` and `result` were stored as 0/1 integers, so I converted them to booleans.
- **Created `is_carry`.** A player is the carry if they have the highest `damageshare` on their team in that game. Each team therefore has exactly one carry per game. Only 10 player rows had no `damageshare`, so they were excluded from the analysis.

| gameid                | league   | side   | position   | result   |   damageshare |   earnedgoldshare | is_carry   |
|:----------------------|:---------|:-------|:-----------|:---------|--------------:|------------------:|:-----------|
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | top        | False    |         0.279 |             0.254 | True       |
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | jng        | False    |         0.208 |             0.19  | False      |
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | mid        | False    |         0.252 |             0.211 | False      |
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | bot        | False    |         0.196 |             0.242 | False      |
| ESPORTSTMNT01_2690210 | LCKC     | Blue   | sup        | False    |         0.065 |             0.103 | False      |

### Univariate Analysis

<iframe
  src="assets/damage-share-hist.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

Damage share is spread between about 0 and 0.5 and is lumpy because it mixes five roles: supports sit near 8% of team damage, while bot and mid laners average about 26%.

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

## Assessment of Missingness

**NMAR:** I believe `ban5` is plausibly NMAR. A team may be missing a ban because it chose not to use one, so whether the value is missing depends on the value itself ("no ban"). Extra data that could explain this would be the draft rules or timing for each match, or a flag for shortened drafts, which would make it MAR.

**Missingness dependency:** I analyzed `goldat25` (gold at 25 minutes), which is missing for 20.4% of player rows. Using permutation tests:

- It **depends on `gamelength`**: games with missing values were about 218 seconds shorter on average (p < 0.001), since games that end before 25 minutes have no value to record.
- It **depends on `league`** (TVD 0.735, p < 0.001): some leagues do not record timeline stats.
- It does **not depend on `side`** (TVD 0, p = 1.0). Blue and Red are missing equally often.

This is consistent with MAR.

TODO: embed the missingness plot (`assets/missingness-league.html`).

## Hypothesis Testing

**Null hypothesis:** every role is the top damage dealer on its team equally often (20% each).
**Alternative hypothesis:** at least one role carries at a different rate than the others.
**Test statistic:** total variation distance (TVD) between the observed carry rates and 20% each.
**Significance level:** 0.05.

Each team has exactly one carry per game and there are five roles, so under the null each team's carry is equally likely to be any of the five. I simulated that world 5,000 times. I chose TVD because it measures the overall distance between two categorical distributions.

The observed TVD was **0.356**, and no simulated TVD exceeded about 0.015, so **p < 0.0002**. I reject the null at the 0.05 level: the data are not consistent with all roles carrying equally often.

<iframe
  src="assets/hypothesis-test-tvd.html"
  width="800"
  height="600"
  frameborder="0"
></iframe>

As a follow-up, bot (38.2%) carries more often than mid (34.5%), a difference of 0.037 that was also very unlikely under chance (permutation test, p < 0.0002). With about 25,000 team-games, even small gaps give small p-values, so the size of the gap matters more than the p-value alone. "Carry" is a definition I chose, and it is partly built into the roles, since supports almost never deal the most damage.

## Framing a Prediction Problem

I predict a player's **role** (`position`: top, jungle, mid, bot or support) from their post-game stats. This is a **multiclass classification** problem with five classes. The roles contribute very differently (damage, gold, farming and vision), so a model that can recover role from stats shows how distinct those contributions are.

**Metric:** accuracy. The classes are balanced, with about 25,000 players per role, so accuracy isn't misleading. I also report macro F1 as a check.

**Time of prediction:** the model is used after a game ends, so every end-of-game stat is available. I leave out `playername` and `champion`, which would give the role away directly. The model uses 125,170 player rows from leagues with complete stats, split 75/25 into training and test sets.

## Baseline Model

My baseline is a logistic regression in a single scikit-learn `Pipeline`. It uses three features: `damageshare` and `earnedgoldshare` (both **quantitative**, standardized with `StandardScaler`) and `side` (**nominal**, one-hot encoded). That is 2 quantitative, 0 ordinal and 1 nominal feature.

It reaches **58.4% test accuracy** (macro F1 0.568), compared with 20% for random guessing. Train accuracy is about the same (58.1%), so it is not overfitting. I don't consider it good: damage and gold shares separate supports from the other roles, but top, mid, bot and jungle overlap heavily on those two stats.

## Final Model

My final model is a **random forest classifier** in a single `Pipeline`. On top of the baseline features I added features based on how each role plays: **kill participation** and **KDA ratio** (supports and junglers join many fights without getting the kills), **damage per gold** (how efficiently a role turns gold into damage) and **vision score per CS** (supports ward heavily and farm little). I also added CS per minute, vision score per minute, wards per minute, damage per minute and gold per minute, which separate jungle and support sharply.

I tuned `max_depth` and `n_estimators` with `GridSearchCV` and 3-fold cross-validation on the training set only. The best combination was no depth limit and 150 trees. The final model reaches about **71.7% test accuracy**, compared with the baseline's **58.4%** on the same test split, an improvement of roughly 13 percentage points.

The confusion matrix shows that supports (97% recall) and junglers (94%) are identified almost perfectly, but top, mid and bot are often confused with each other (50-62% recall), since those three roles overlap heavily in damage, gold and farming.

## Fairness Analysis

I checked whether the final model performs differently for players in the **LCK** (Group X) than for players in all other leagues (Group Y), using **accuracy**.

**Null hypothesis:** the model's accuracy is the same for LCK and other leagues, and any difference is due to chance.
**Alternative hypothesis:** the model's accuracy differs between the two groups.
**Test statistic:** the absolute difference in accuracy. **Significance level:** 0.05.

The model was 74.9% accurate for LCK players and 71.6% for all others, a difference of 3.3 points. A permutation test with 5,000 shuffles gave **p = 0.021**, so I reject the null at the 0.05 level: the data are consistent with the model being somewhat more accurate for LCK players, not less. The LCK group is small (1,147 test players), so this is modest evidence.
