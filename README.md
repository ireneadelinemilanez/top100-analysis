# New York Times Top 100 vs. NYC Restaurant Representation

This project compares the borough and cuisine representation of The New York Times 2026 Top 100 restaurant list with a sample of New York City restaurants derived from DOHMH inspection records. It was created as an assignment for CUNY Newmark Journalism School's Data Journalism class.

## Data

### New York Times Top 100

[`data/NYT_Top100_html.rtf`](data/NYT_Top100_html.rtf) is an HTML-formatted copy of the NYT Top 100 webpage. [`notebooks/NYT_data.ipynb`](notebooks/NYT_data.ipynb) parses the embedded restaurant records with Beautiful Soup and counts each borough and cuisine label.

- The list contains 100 restaurants.
- Restaurants can have multiple borough and cuisine tags, so the NYT totals are 109 borough appearances and 147 cuisine labels.
- Borough labels and cuisine tags are reported exactly as represented by the source, except for mapping the Bronx label to "The Bronx" in the analysis notebooks.

### NYC DOHMH restaurant inspections

[`data/DOHMH_New_York_City_Restaurant_Inspection_Results_20261128.csv`](data/DOHMH_New_York_City_Restaurant_Inspection_Results_20261128.csv) comes from the New York City Department of Health and Mental Hygiene Open Data record export. The export contains 99,530 inspection rows and 21,153 unique restaurant IDs (`CAMIS`). Inspection dates in the file range from November 29, 2025 to November 25, 2026.

Each restaurant is counted once using its first row for `CAMIS`. Five of the 21,153 restaurants have a missing or `"0"` borough and are excluded from borough counts. There are no missing cuisine descriptions among the unique restaurants.

Columns in the analysis include:

- `CAMIS` — unique restaurant identifier
- `DBA` — restaurant name
- `BORO` — borough
- `CUISINE DESCRIPTION` — DOHMH cuisine label
- `INSPECTION DATE` — date of inspection

The DOHMH data is used as a broad comparison baseline, not as a complete count of every restaurant in New York City.

## Methodology

- [`notebooks/NYT_data.ipynb`](notebooks/NYT_data.ipynb) extracts restaurant records from the saved NYT page, counts borough and cuisine tags, and writes count CSVs.
- [`notebooks/NYCrestaurants_data.ipynb`](notebooks/NYCrestaurants_data.ipynb) loads the DOHMH export, and removes duplicates with `CAMIS`, and counts restaurants by borough and cuisine.
- [`notebooks/Borough_analysis.ipynb`](notebooks/Borough_analysis.ipynb) calculates borough percentages and representation ratios, then creates a comparison chart.
- [`notebooks/Cuisine_analysis.ipynb`](notebooks/Cuisine_analysis.ipynb) maps detailed cuisine labels into broad regional or food-format categories, calculates percentages and representation ratios, and creates a chart.

The borough representation ratio is NYT percentage divided by NYC percentage. A ratio above 1 means the category is more represented among NYT borough appearances; a ratio below 1 means it is less represented among the NYT list.

## Outputs

- [`outputs/NYTborough_counts.csv`](outputs/NYTborough_counts.csv) — NYT borough appearance counts
- [`outputs/NYCborough_counts.csv`](outputs/NYCborough_counts.csv) — NYC restaurant counts by borough
- [`outputs/Borough_Comparison.csv`](outputs/Borough_Comparison.csv) — borough percentages and representation ratios
- [`outputs/Borough_Comparison.png`](outputs/Borough_Comparison.png) — borough pie chart comparison
- [`outputs/NYTcuisine_counts.csv`](outputs/NYTcuisine_counts.csv) — NYT detailed cuisine counts
- [`outputs/NYCcuisine_counts.csv`](outputs/NYCcuisine_counts.csv) — NYC detailed cuisine counts
- [`outputs/Cuisine_Comparison.csv`](outputs/Cuisine_Comparison.csv) — broad cuisine percentages and representation ratios
- [`outputs/Cuisine_Comparison.png`](outputs/Cuisine_Comparison.png) — broad cuisine bar chart comparison

Percentages should be interpreted according to the unit of each count. NYT borough percentages use 109 borough appearances, while NYT cuisine percentages use 147 cuisine labels; NYC percentages use one restaurant per unique `CAMIS`.

## Running the analysis

- Python 3
- The Python libraries specified in [requirements.txt](requirements.txt)

## Licensing

The code and documentation in this repository are available under the [MIT License](LICENSE). Source data is subject to the terms of the New York Times and New York City, respectively; consult those providers for reuse conditions.

## Feedback / Questions

Contact Irene Adeline Milanez at i.milanez16@journalism.cuny.edu.
