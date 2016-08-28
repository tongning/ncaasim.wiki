## Windows
Head to the [releases page](https://github.com/tongning/ncaasim/releases) and download the `.exe` file corresponding to the latest release. Launch the downloaded file (a self-extracting ZIP) and specify a location for the extracted files.

Once extraction completes, open the folder location you specified. You will need to update two files:
* Teams.csv - this file is provided by the Kaggle competition and can be downloaded by logging in to the Kaggle site. It assigns a numeric code to each team and is used for generating a Kaggle submission file. Delete the existing file and replace it with the latest one from Kaggle. If it is not named `Teams.csv`, be sure to rename it.
* settings.csv - this is where your input goes. Once you have a binary logistic regression model created and the corresponding data for each team, you will enter it here. See the "Formatting the Settings file" section for instructions on entering data into this file.

Once both files have been updated, open `runsim.exe`. Click the Run button. Once the program finishes, check the output window for errors.

If everything completes successfully, you should see a few new files in the folder:
* out.csv - a probability table showing the probabilities of each team winning each round
* kaggle_output.csv - a file that can be submitted to the Kaggle March Madness competition.
* all_matches.csv - a human-readable version of the Kaggle submission file, showing the win probabilities for every possible pair of teams


## Linux/Mac
Head to the [releases page](https://github.com/tongning/ncaasim/releases) and download the `Source Code (zip)` file corresponding to the latest release. Extract the ZIP to a location of your choice. Follow the instructions in the Windows section above for updating `Teams.csv` and `settings.csv`.

Finally, ensure you have python installed on your computer, and use python to launch `runsim.py`.