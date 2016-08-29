`settings.csv` is a comma-separated values (CSV) file that contains a binary linear regression model (presumably created using an external program like Minitab), the data values for each team for every predictor included in the model, and the initial ordering of the teams on the bracket. It is initially populated with fake data, so you will need to update it before running the program. The recommended way to edit `settings.csv` is to use Excel, or another spreadsheet program of your choice.

The top section of the file defines the binary linear regression model and is mostly self-explanatory:
![Model section](http://imgur.com/download/KNYgbOp)

You can create rows for as many predictors as you need. Feel free to give them descriptive names. If you have any categorical predictors, scroll down to the `Categorical predictors` section below.

### Categorical predictors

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