# Winning Space Race with Data Science – SpaceX Falcon 9 Landing Prediction

IBM Data Science Professional Certificate – Applied Data Science Capstone.

Goal: predict whether the Falcon 9 first stage will land successfully, to estimate the cost of a launch.

## Notebooks

| Step | File |
|---|---|
| 1. Data collection – SpaceX API | `jupyter-labs-spacex-data-collection-api.ipynb` |
| 2. Data collection – Web scraping | `jupyter-labs-webscraping.ipynb` |
| 3. Data wrangling | `labs-jupyter-spacex-Data wrangling.ipynb` |
| 4. EDA with SQL | `jupyter-labs-eda-sql-coursera_sqllite.ipynb` |
| 5. EDA with data visualization | `edadataviz.ipynb` |
| 6. Interactive map with Folium | `lab_jupyter_launch_site_location.ipynb` |
| 7. Dashboard with Plotly Dash | `spacex_dash_app.py` |
| 8. Machine learning prediction | `SpaceX_Machine_Learning_Prediction_Part_5.ipynb` |

## Final presentation

`SpaceX_Capstone_Presentation.pdf`

## Tools

Python, pandas, NumPy, requests, BeautifulSoup, SQLite, Seaborn, Matplotlib, Folium, Plotly Dash, scikit-learn.

## Main results

- 90 Falcon 9 launches, 4 launch sites, overall landing success rate about 67%
- Success rate increases over the years; KSC LC-39A has the highest success ratio
- Best model: Decision Tree, 94.4% accuracy on the test set (18 records); SVM, Logistic Regression and KNN reach 83.3%
