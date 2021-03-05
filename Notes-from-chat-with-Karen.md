Data ingestion:
* Use Python scripts to pull in data (not just downloaded CSVs). Process should be repeatable from beginning to end
* Decide on storage method and create a pipeline to that storage solution
* Decide on data architecture
* Look into Armchair Analytics for inexpensive option
* Use postseason data or not?

Data cleaning/feature engineering:
* Think through how we're going to do entity resolution (being able to differentiate between players)
> Fuzzy matching is an option
> Year + team + jersey number might be better than player name
> Add time element to help predict outcome
* Use pandas lag data method to analyze prior week data to predict outcome

Packages:
* Long Short-Term Memory for time series analysis
* Yellowbrick

Machine Learning methods:
* 80/20 train/test split
* 12 folds for k-folds method
* Make different machine learning models for different positions