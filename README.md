# Olympics Analysis Dashboard

An interactive Streamlit dashboard for exploring historical Olympic Games data. The app provides medal tallies, overall trend analysis, country-specific breakdowns, and athlete-focused visualizations built from the athlete_events dataset.

## Features

- Medal tally by year and country
- Overall Olympic trends across editions, cities, sports, athletes, and participating nations
- Country-wise analysis with medal history, sport performance heatmaps, and top athletes
- Athlete-wise analysis covering age, height, weight, medal distribution, and gender participation trends

## Project Structure

- [app.py](app.py) - Streamlit application entry point
- [helper.py](helper.py) - Analysis and aggregation helper functions
- [preprocess.py](preprocess.py) - Data preprocessing logic
- [noc_region.csv](noc_region.csv) - NOC to region mapping
- [athlete_events.zip](athlete_events.zip) - Olympic athlete event dataset archive used by the app
- [requirements.txt](requirements.txt) - Python dependencies
- [Procfile](Procfile) - Deployment command for Streamlit hosting
- [setup.sh](setup.sh) - Streamlit server configuration for deployment

## Requirements

- Python 3.9 or later
- The bundled dataset files must remain in the project root

## Installation

1. Clone the repository.
2. Create and activate a virtual environment.
3. Install the dependencies:

```bash
pip install -r requirements.txt
```

## Run Locally

Start the dashboard with:

```bash
streamlit run app.py
```

The app reads `athlete_events.zip` and `noc_region.csv` from the project root, preprocesses the data, and launches the dashboard in your browser.

## Deployment Notes

The repository includes a `Procfile` and `setup.sh` for Streamlit-based deployment environments. The startup command is:

```bash
sh setup.sh && streamlit run app.py
```

## Data Processing

Before analysis, the app:

1. Filters the dataset to Summer Olympics only
2. Merges athlete records with NOC region data
3. Removes duplicate rows
4. Adds medal indicator columns for analysis

## Dashboard Sections

- Medal Tally: compare medals across years and countries
- Overall Analysis: view global participation and success trends
- Country-Wise Analysis: inspect one country in detail
- Athlete-Wise Analysis: compare athlete demographics and medal distributions

## Troubleshooting

- If the app fails to start, confirm that `athlete_events.zip` exists in the repository root.
- If Streamlit cannot find a port in deployment, ensure the hosting platform sets the `PORT` environment variable.
- If plots do not render, verify that all required packages from `requirements.txt` are installed.
