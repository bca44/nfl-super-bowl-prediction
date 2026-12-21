# NFL Super Bowl Prediction

Can NFL regular-season performance be used to predict which team will win the Super Bowl?

This project explores that question using NFL team and schedule data from [nflverse](https://nflverse.nflverse.com/). It began as an R-based analysis and was later rebuilt and expanded in Python, providing an opportunity to improve both the predictive approach and my data science workflow.

## Project Overview

The project is split into two iterations:

### V1 — R & Logistic Regression

The first iteration establishes a baseline approach using R.

NFL regular-season data is cleaned and transformed into team-level offensive and defensive metrics. Exploratory analysis is used to identify potentially useful predictors before fitting logistic regression models to estimate each team's probability of winning the Super Bowl.

The analysis includes:

- Data import and cleaning with `nflreadr` and the tidyverse
- Feature engineering of per-game offensive and defensive statistics
- Exploratory data analysis and visualization with `ggplot2`
- Correlation analysis and feature selection
- Logistic regression modeling
- Season-based training and validation
- Ranking teams by predicted Super Bowl probability

The final model showed that basic regular-season statistics contain useful information, but were not sufficient to consistently identify the eventual champion. This became the starting point for the second iteration.

**Tools:** R, R Markdown, tidyverse, ggplot2, nflreadr

[View V1](./nfl-super-bowl-prediction-v.1/)

---

### V2 — Python & Random Forest

The second iteration revisits the same research question in Python while expanding both the data pipeline and modeling approach.

The analysis adds features covering team results, efficiency, turnovers, special teams, and penalties. Models are trained on the 2002–2020 seasons and evaluated on unseen seasons from 2021–2025.

Two models are compared:

1. **Logistic Regression** — a baseline comparable to the first iteration
2. **Random Forest** — used to capture nonlinear relationships and interactions between team-performance metrics

Feature engineering includes metrics such as:

- Win percentage and point differential
- Passing and rushing EPA
- Touchdowns and turnovers per game
- Defensive sacks, QB hits, and takeaways
- Field goal and punting performance
- Penalty yards per game

The Random Forest generally improved the ranking of eventual champions compared with the logistic regression model, although neither model consistently predicted the Super Bowl winner. The results illustrate both the complexity of sports prediction and the limitations of modeling team success from season-level statistics alone.

**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, nflreadpy

[View V2](./nfl-super-bowl-prediction-v.2/)

## Model Validation

Rather than randomly splitting observations, both iterations preserve the time structure of the data by training on earlier seasons and evaluating predictions on later, unseen seasons.

In V2, each model assigns every team a probability of winning the Super Bowl and ranks teams within each season by that probability. This makes it possible to evaluate not only whether the model selected the champion outright, but how highly it ranked the eventual winner.

The Random Forest improved substantially on several validation seasons, ranking the 2021 Rams 3rd, the 2024 Eagles 6th, and the 2025 Seahawks 2nd. The 2022 and 2023 Chiefs remained notable cases where the logistic regression model performed better.

## What I Learned

This project became as much an exercise in iteration as prediction. Moving from the first R model to the expanded Python version required reconsidering feature selection, validation strategy, model choice, and how NFL performance should be represented quantitatively.

The project also reinforced an important limitation: predicting a championship is a much more complex problem than identifying a generally strong team. Season-level statistics capture part of that relationship, but substantial information is still lost when individual games, matchups, players, and other contextual factors are reduced to aggregate metrics.

## Future Work

Potential next steps include:

- Additional feature engineering and model tuning
- Player- and game-level statistics
- Strength-of-schedule and opponent-adjusted metrics
- Investigation of teams that consistently outperform model expectations
- Additional classification and ranking approaches
- Testing predictions prospectively on future NFL seasons

## Data

NFL data is accessed through the open-source [nflverse](https://nflverse.nflverse.com/) ecosystem using `nflreadr` in R and `nflreadpy` in Python.
