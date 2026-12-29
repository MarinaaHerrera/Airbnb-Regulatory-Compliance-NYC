# NYC Airbnb Listings and Housing Code Violations

**Authors:** Marina Herrera and Angelina Ramola (Florida State University)

## Question
Are Airbnb listings located in buildings with housing code violations more concentrated in some New York City boroughs than others?

## Approach
1. Cleaned 20,758 Airbnb listings and 10.5 million NYC housing maintenance violations with Pandas.
2. Limited both datasets to January 2022 through January 2024.
3. Matched listings to violations by location, using coordinates rounded to four decimals (about 11 meters).
4. Compared boroughs with a chi-square test and Welch's ANOVA, then modeled the flag with logistic regression, using SMOTE to handle class imbalance.

## Findings

| Borough | Matched records with a violation | Average price |
| :--- | ---: | ---: |
| Bronx | 54.6% | $95.89 |
| Manhattan | 42.2% | $186.00 |
| Brooklyn | 39.9% | $170.19 |
| Queens | 14.0% | $123.47 |
| Staten Island | 5.8% | $119.07 |

- The violation rate differs by borough, and the Bronx has the highest rate and the lowest average price.
- With SMOTE, the model's recall on flagged records rose from 33% to 71%, while accuracy fell from 66% to 57%. We chose recall because missing a risky listing costs more than an extra inspection.

## Limitations
- **Records, not listings.** A listing appears once for every violation it matches, so the figures above describe 27,933 matched records rather than 17,986 individual listings. This also makes the statistical tests look more certain than they are. The next step is to reduce the data to one row per listing and rerun the analysis.
- **Not proof of fraud.** The notebook calls the flag `fraud_flag`, but it only means the location matches a building with a violation.
- **Approximate matching.** Rounded coordinates can match the wrong building. Parcel IDs would be more accurate.

## Files
- `nyc_airbnb_fraud_analysis.ipynb`: data cleaning, matching, tests and model
- `nyc_airbnb_market_report.pdf`: written report, with a correction page at the front
- `nyc_airbnb_compliance_presentation.pptx`: slide deck

The source data is not included. It comes from an Airbnb open data file and the NYC Open Data housing maintenance code violations dataset.

## Tools
Python (Pandas, NumPy, SciPy, statsmodels, scikit-learn, imbalanced-learn, Matplotlib, Seaborn), Jupyter

## Corrections
December 2026: fixed the borough labels on the average price chart, which had shown the Bronx as the most expensive borough, and updated the slides to match.
