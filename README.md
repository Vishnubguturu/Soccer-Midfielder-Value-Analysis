# Project Overview - Soccer Midfielder Value Analysis

Widely considered one of if not the most popular sport in the world, soccer serves as a global economic engine, where premium clubs pour millions into transfer fees based on perceived player worth. Despite this, there remains ambiguity on which statistics are the best predictors of market value. Our project aims to analyze the performance of Premier League midfields from 2017 to 2020 to determine which metrics best predict their market value. Using regression analysis and correlation matrices, we looked to isolate the metrics indicative of higher performance so that we would be able to (somewhat) accurately predict players' value outside the scope of the testing set. Because there was no single dataset with all necessary information, we combined two complementary Kaggle sources to build a player-season table with stats and value metrics for each Premier League midfielder.

After merging the sets, we cleaned and tidied the data to have a list of sixty five midfielders with relevant information. We then used regression and various graphing techniques to visualize the results. We observed that offensive metrics like goals and assists, alongw ith age, were strong predictors of market value. This was especially trie up to a threshold of 0.6 goals per match, beyond which gains plateaued. Our linear regression model achieved an R^2 of 0.78, while our random forest model reinforced this but was more prone to skewing by high-value outliers. On our tests for nationality and club effects, we were unable to draw any conclusions or notice any substantial effects in player values. All in all, our analysis supported our hypothesis that offensive prowess and youth played key roles in value, while other factors struggled to have a noticeable impact over the players tested.

## Key Findings
- Offensive metrics (goals, assists, penalty attempts) are the strongest 
  predictors of market value
- Linear regression model achieved R² of 0.78
- Age shows significant negative correlation — younger players command 
  higher market values
- Nationality and club affiliation showed no statistically significant 
  effect on market value
- Random forest model reinforced regression findings but was more 
  susceptible to skewing by high-value outliers

## Methods
- Merged two complementary Kaggle datasets (571 + 560 player-season rows)
- Correlation matrix to identify top predictive features
- Linear Regression model (scikit-learn)
- Random Forest Regressor (scikit-learn)
- Kruskal-Wallis test for nationality and club effects

## Tech Stack
Python, pandas, scikit-learn, seaborn, matplotlib, scipy

## How to Run
1. Clone the repo
2. Install dependencies: `pip install pandas scikit-learn seaborn matplotlib scipy`
3. Open `Soccer-midfielder-value-analysis.ipynb` in Jupyter Notebook
4. Run all cells in order

## Data Sources
- [English Premier League Players Statistics](https://www.kaggle.com/code/desalegngeb/english-premier-league-players-statistics/input)
- [2017-2019 Football Stats](https://github.com/akarshsinghh/Football-Player-Market-Value-Prediction)

## Contributors
Vishnu Babu Guturu, Karthik Sankaran, Shaan Bhakta, Orlev Kuknariev, Akshat Alurkar