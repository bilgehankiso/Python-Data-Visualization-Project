# Python Data Visualization Project

## Project Overview

A Jupyter notebook project that explores weather measurements for selected U.S. cities and visualizes trends
such as temperature, humidity, pressure, and weather descriptions.

## Features and Flow

- Loads city attributes and weather CSV tables into pandas data frames.
- Derives month/year fields and groups measurements for analysis.
- Creates Matplotlib and Seaborn plots, including city/year comparisons and polynomial regression examples.

## Technology Stack

- Python and Jupyter.
- Imports include pandas, NumPy, Matplotlib, Seaborn, and scikit-learn preprocessing/regression utilities.
- No dependency manifest or pinned versions are present.

## Repository Structure

- `PROJE.ipynb`: the project's notebook and analysis workflow.
- The notebook expects external CSV datasets in its working directory.

## Setup and Run

Install Python, Jupyter, and the imported packages (`pandas`, `numpy`, `matplotlib`, `seaborn`, and
`scikit-learn`), then run:

```sh
jupyter lab
```

Open `PROJE.ipynb` and execute its cells. No automated tests are included.

## Architecture and Integrations

The notebook reads `city_attributes.csv`, `humidity.csv`, `pressure.csv`, `temperature.csv`, and
`weather_description.csv` from relative paths and performs local analysis; no service or database is configured.

## Roadmap and Known Limitations

- The five CSV inputs are not committed, so plots cannot be reproduced from the repository alone.
- The notebook contains analysis questions and plots rather than a reusable application interface.
- No TODO/FIXME markers were found.

## Verification Required

Dataset provenance, licensing, and the intended package versions are not specified in the repository.
