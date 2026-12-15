# Establishing the Run
### A Data-Driven Evaluation of NFL Offensive Strategy

## Project Overview

"Establishing the run" is a widely accepted football philosophy suggesting that an effective early rushing attack creates opportunities for greater passing efficiency later in a game.

This independent sports analytics project evaluates whether this philosophy is supported by statistical evidence using five seasons of NFL play-by-play data.

## Research Question

Does first-quarter rushing frequency or efficiency have a statistically significant relationship with subsequent passing performance after accounting for offensive ability, opponent defensive strength, and game situation?

## Dataset

- **Source:** nflverse, accessed through nflreadpy
- **Seasons:** 2021–2025
- **NFL Teams:** 32
- **Games:** 1,359
- **Offensive Plays Analyzed:** 167,152
- **Final Analytical Observations:** 2,551 team-game observations

## Methodology

1. **Data Collection and Cleaning:** Extracted NFL play-by-play data and filtered relevant offensive plays.
2. **Feature Engineering:** Aggregated first-quarter rushing metrics and subsequent passing performance.
3. **Control Variables:** Calculated historical offensive efficiency, opponent defensive strength, and game situation metrics.
4. **Exploratory Data Analysis:** Examined distributions, correlations, and relationships between rushing and passing performance.
5. **Hypothesis Testing:** Conducted Pearson correlation tests, Welch's t-tests, and effect size calculations.
6. **Regression Modeling:** Evaluated relationships using multiple linear regression, control variables, and nonlinear specifications.

## Key Findings

- First-quarter rushing frequency demonstrated virtually no correlation with subsequent passing efficiency (r = -0.0052).
- First-quarter rushing efficiency demonstrated a weak positive correlation with subsequent passing efficiency (r = 0.0461).
- Rushing success rate exhibited the strongest correlation among the rushing metrics examined (r = 0.0688), although the relationship remained weak.
- After accounting for control variables, the original regression models did not identify statistically significant relationships between early rushing frequency or efficiency and subsequent passing efficiency.

## Key Visualizations

### Correlation Analysis

![Correlation Heatmap](visualizations/correlation_heatmap.png)

### Rushing Frequency vs. Rushing Efficiency

![Rushing Frequency and Efficiency](visualizations/rushing_frequency_efficiency.png)

### Regression Analysis

![Regression Coefficients](visualizations/regression_coefficients.png)

## Conclusion

The results provide limited statistical evidence supporting the philosophy of establishing the run specifically to improve subsequent passing efficiency.

Although effective early rushing initially demonstrated a weak positive association with later passing performance, this relationship was no longer statistically significant after accounting for relevant control variables.

These findings do not diminish the broader strategic value of an effective rushing attack but suggest that offenses should not prioritize early rushing volume solely to improve subsequent passing performance.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- nflreadpy
- Google Colab

## Project Files

- [Complete Analysis Notebook](Establishing_the_Run.ipynb)

## Reproducing the Analysis

1. Download the Jupyter Notebook.
2. Open the notebook in Google Colab.
3. Install the required dependencies as indicated in the notebook.
4. Execute the notebook sequentially to reproduce the analysis.

## Limitations

- Observational data cannot establish causation.
- First-quarter rushing efficiency can be sensitive to small sample sizes.
- Historical team efficiency does not capture every aspect of personnel, injuries, or defensive schemes.
- Play-by-play data does not fully capture defensive alignment or play-action mechanics.

## Author

**Brady Currier**

Worcester Polytechnic Institute

Data Science & Business Analytics | Collegiate Football Player

Independent Sports Analytics Project
