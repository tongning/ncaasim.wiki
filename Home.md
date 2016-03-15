### Categorical variables

To specify a categorical predictor, include the word "categorical!" somewhere in the predictor name (including the exclamation point) at the top of the settings file. Then, in the columns to the right, list each possible level, followed by the coefficient associated with that level. Include zero as a level. An example is shown below:

| Tournament Year            | 2016  |   |   |      |    |      |
|----------------------------|-------|---|---|------|----|------|
| Simulation Runs            | 10000 |   |   |      |    |      |
| Round of                   | 64    |   |   |      |    |      |
| Number of predictors       | 2     |   |   |      |    |      |
| Constant                   | 0     |   |   |      |    |      |
| Predictor 1 Coefficient    | 0.34  |   |   |      |    |      |
| Predictor 2 - categorical! | 0     | 0 | 1 | 0.45 | -1 | 0.65 |

Predictor 2 is categorical, the level zero is associated with a coefficient of 0, the level 1 is associated with a coefficient of 0.45, and the level -1 is associated with a coefficient of 0.65.