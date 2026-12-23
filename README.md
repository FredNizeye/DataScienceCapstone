# SpaceX Falcon 9 First-Stage Landing Prediction

Lab work for IBM's **Applied Data Science Capstone** on Coursera. The project uses SpaceX launch records to explore what affects first-stage landings and to train models that predict whether a booster will land.

## Notebooks

| Step | Notebook | What it covers | Main tools |
| --- | --- | --- | --- |
| 1 | [Data collection API](notebooks/01_data_collection_api.ipynb) | SpaceX launch data requested as JSON, filtered to Falcon 9, missing payloads filled with the mean | requests, pandas |
| 2 | [Web scraping](notebooks/02_web_scraping.ipynb) | Falcon 9 and Falcon Heavy launch tables scraped from a June 2021 Wikipedia snapshot into 121 rows | requests, BeautifulSoup, pandas |
| 3 | [Data wrangling](notebooks/03_data_wrangling.ipynb) | Missing values, launch and orbit counts, landing outcome labels | pandas, NumPy |
| 4 | [EDA with SQL](notebooks/04_eda_sql.ipynb) | Ten queries on sites, payloads, boosters and landing outcomes | SQLite, ipython-sql |
| 5 | [EDA with visualization](notebooks/05_eda_visualization.ipynb) | Charts by flight number, payload, site, orbit and year; feature preparation | pandas, seaborn, Matplotlib |
| 6 | [Launch site map](notebooks/06_launch_site_map_folium.ipynb) | Interactive map of launch sites, launch outcomes and distances to the coast, railway, highway and nearest city | Folium, pandas |
| 7 | [Machine learning prediction](notebooks/07_machine_learning_prediction.ipynb) | Logistic regression, SVM, decision tree and KNN, tuned with 10-fold grid search | scikit-learn |

Step numbers follow the order of the course labs.

## Dashboard

[`dashboard/spacex_dash_app.py`](dashboard/spacex_dash_app.py) is a Plotly Dash app with a launch site dropdown, a payload range slider, a success pie chart and a payload scatter plot.

To run it, put the course file `spacex_launch_dash.csv` in the `dashboard` folder, then:

```bash
pip install dash pandas
cd dashboard
python spacex_dash_app.py
```

Open the address shown in the terminal, usually `http://127.0.0.1:8050`.

## Running the notebooks

You can read the notebooks, with their saved results, directly on GitHub. The exception is the interactive maps in step 6, which GitHub does not display. [Open that notebook in nbviewer](https://nbviewer.org/github/FredNizeye/DataScienceCapstone/blob/main/notebooks/06_launch_site_map_folium.ipynb) to see them.

- **Steps 1 to 4** run in Jupyter with Python 3.
- **Steps 5, 6 and 7** were run in JupyterLite. They load packages with `piplite` and data with `js.fetch`, so those cells need changing to run in standard Jupyter.

The notebooks download their data from IBM Skills Network and Wikipedia, so they need an internet connection.

## Credits

The lab templates, instructions and datasets are from IBM Skills Network.
