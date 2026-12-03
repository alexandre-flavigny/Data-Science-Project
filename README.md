# Earthquake database (1965–2016): from raw records to indicators

Final project of the **Programming for Data Science** course (ESILV, Prof. Hugo Alatrista-Salas, 2026–2027).

We apply the Knowledge Discovery in Databases (KDD) process to a real multidimensional dataset, the worldwide catalogue of significant earthquakes recorded by the USGS between 1965 and 2016, and build four indicators: a grouping query, frequent patterns, a forecast and a spatial clustering. A second dataset, the tectonic plate boundaries of the PB2002 model, is used to interpret them, and an interactive 3D dashboard presents the results.

## Team

| Member | Role |
|---|---|
| Alexandre Flavigny | Team head |
| Dorian Courcelle | Team member |
| Marc Chen | Team member |
| Raphael Delavictoire | Team member |
| Mohamed Diawara | Team member |

## Datasets

### Main dataset

**Significant Earthquakes, 1965–2016**, USGS / National Earthquake Information Center, distributed on Kaggle: https://www.kaggle.com/datasets/usgs/earthquake-database

23,412 seismic events (magnitude 5.5 or more), 21 columns, along three dimensions:

| Dimension | Columns |
|---|---|
| Temporal | `Date`, `Time` |
| Spatial | `Latitude`, `Longitude`, `Depth` |
| Analytical | `Magnitude`, `Magnitude Type`, `Type`, measurement details (errors, number of stations, etc.) |

**Cleaning decisions** (justified in the notebook):
- 180 events that are not natural earthquakes (175 nuclear explosions, 4 explosions, 1 rock burst) are removed: 23,232 earthquakes remain.
- 3 earthquakes with a negative depth (a measurement artefact) are kept, except where depth categories are needed.
- Technical columns with many missing values (magnitude error, horizontal error, etc.) are not used by the analyses.

### Second dataset (interpretation)

**PB2002 plate boundaries**: P. Bird (2003), *An updated digital model of plate boundaries*, Geochemistry, Geophysics, Geosystems 4(3), 1027. GeoJSON version by H. Ahlenius: https://github.com/fraxen/tectonicplates (ODC Attribution License). 5,824 boundary segments between 52 plates, each with its class (subduction zone, spreading ridge, transform fault, collision, rift...).

For every earthquake we compute the distance to the nearest plate boundary and to the nearest subduction trench, and the name and class of that boundary. The indicators are computed without it; it is used afterwards to read them:
- 85.7 % of earthquakes lie within 200 km of a plate boundary.
- The median distance to a subduction trench grows with depth (125 km shallow, 210 km intermediate, 503 km deep), yet 98 % of deep earthquakes lie within 1,000 km of a trench: deep earthquakes happen inside the sinking plate.
- 54.6 % of the length of subduction trenches is tropical, against 46.8 % of all boundaries, which is consistent with the depth → tropical rules of indicator 2.
- 14 of the 15 DBSCAN clusters are named after a subduction zone; the other one is the India / Eurasia collision.

## Indicators

| # | Query | Method | Main result |
|---|---|---|---|
| 1 | How do counts and magnitudes differ with depth? | Grouping into shallow (< 70 km), intermediate (70–300 km) and deep (≥ 300 km) earthquakes | 80 % of earthquakes are shallow; mean magnitude barely changes with depth |
| 2 | Which characteristics occur together? | Apriori on depth group, magnitude range and latitude band; rules with confidence ≥ 30 % and lift ≥ 1.10 | Intermediate and deep earthquakes are 19–25 % more frequent in tropical latitudes than chance would suggest |
| 3 | Can yearly counts be forecast? | Exponential smoothing and ARIMA (d chosen by an ADF test, p and q by AIC), trained on 1965–2006, tested on 2007–2016, compared with a 5-year mean | No method beats the simple 5-year mean (MAE about 60 earthquakes per year) |
| 4 | Where are earthquakes concentrated? | DBSCAN with the haversine distance; radius (200 km) justified by a k-distance curve and a sensitivity table | 15 clusters along the main seismic belts; 28 % of earthquakes stay unclustered |

Every indicator is explained in a markdown cell of the notebook: how it is computed, what it represents and how to read it.

## Repository structure

```
Data-Science-Project/
├── README.md
├── requirements.txt
├── data/
│   ├── database.csv                        # USGS earthquake catalogue (Kaggle)
│   └── plate_boundaries_PB2002_steps.json  # second dataset: plate boundaries
├── notebooks/
│   └── Flavigny_notebook.ipynb   # the whole project: functions + main block
├── dashboard/                    # page template, 3D library (three.js) and Earth images (NASA)
└── Flavigny_dashboard.html       # the dashboard, written by the notebook (evidence that it works)
```

The notebook follows the course template: team and GitHub link, imports, function definitions (each with a comment giving its name, input and output), then a **main block** that calls every function in order:

1. data collection and column overview
2. data quality and cleaning
3. exploration (distributions, yearly counts, map)
4. indicator 1: grouping by depth
5. indicator 2: frequent patterns (Apriori)
6. indicator 3: forecasting yearly counts
7. indicator 4: spatial clustering (DBSCAN)
8. second dataset: plate boundaries, used to interpret the indicators
9. dashboard: writes `Flavigny_dashboard.html` and opens it

## How to run

**Locally**

```bash
git clone https://github.com/alexandre-flavigny/Data-Science-Project.git
cd Data-Science-Project
pip install -r requirements.txt
jupyter notebook notebooks/Flavigny_notebook.ipynb
```

Then run all cells (*Run → Run All Cells*). The notebook finds the data folder by itself; the whole run takes less than a minute and ends by opening the dashboard in the browser.

**In Google Colab**

Put the repository folder in Google Drive under `MyDrive/Data Science Project/`, open the notebook in Colab and run all cells. The notebook mounts Drive and reads the data from there. Colab cannot open a browser window: download `Flavigny_dashboard.html` (link printed at the end) and open it on your computer.

## Dashboard

`Flavigny_dashboard.html` is a single, self-contained page (no server, no installation): open it in a recent Chrome, Edge, Firefox or Safari. It shows the dataset and the team, and the 23,232 earthquakes on an interactive 3D globe with the plate boundaries.

| Tab | Content |
|---|---|
| Overview | Timeline replay of the earthquakes, earthquakes per year, plate boundaries on/off |
| Q1 Depth | The three depth groups (click to isolate them) and their distance to subduction trenches |
| Q2 Patterns | The association rules (click a rule: the earthquakes that follow it light up) |
| Q3 Forecast | Yearly counts, the three forecasts of 2007–2016 and their errors |
| Q4 Clusters | The 15 DBSCAN clusters, named after their plate boundary (click to fly to one) |

Clicking an earthquake shows its magnitude, date, depth, nearest plate boundary and cluster. The **Tour** button walks through the main results in six steps, for the presentation.
