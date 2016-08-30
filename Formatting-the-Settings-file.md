`settings.csv` is a comma-separated values (CSV) file that contains a binary linear regression model (presumably created using an external program like Minitab), the data values for each team for every predictor included in the model, and the initial ordering of the teams on the bracket. It is initially populated with fake data, so you will need to update it before running the program. The recommended way to edit `settings.csv` is to use Excel, or another spreadsheet program of your choice.

The top section of the file defines the binary linear regression model and is mostly self-explanatory:
![Model section](http://imgur.com/download/KNYgbOp)

You can create rows for as many predictors as you need. Feel free to give them descriptive names. If you have any categorical predictors, scroll down to the `Categorical predictors` section below.


The middle section of the file lists the teams playing in the tournament and the values of each predictor for each of the teams. **The teams must be listed in the order they are listed on the initial bracket, going from top to bottom on the left-hand side of the bracket, and then from top to bottom on the right-hand side of bracket.** The program assumes that the first team listed will play against the second team, the third team will play against the fourth team, etc. Listing teams in a different order will result in incorrect output. There should be 64 teams* listed in this section.

The predictor values should be placed in columns, from left to right in the same order they were listed in the top section. Create as many columns as you need for all of your predictors.

The `Wins so far` column allows you to recalculate probabilities after rounds have completed. For instance, once you know the results for the Round of 64, you can re-run the program with `1` in each column for every team that won the Round of 64. Do not include play-in games in the win count.

Note that the `Bracket Position` column is not read by the program; you can put any descriptive information of your choice into this column.

*ncaasim does not yet consider play-in games. Of the eight teams that will compete in a play-in, select the four that are likely to win to include among the 64 teams. The remaining four teams should be listed in the bottom section of the file.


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