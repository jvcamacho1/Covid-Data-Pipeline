# Covid-Data-Pipeline

This repository contains a simple example of a data pipeline using Databricks that processes and presents data related to COVID-19 infections in the USA. The pipeline consists of several stages, each of which is performed using Python and PySpark in separate notebooks. The pipeline is executed using the Databricks workflow, which allows for the automation and scheduling of tasks.



<p align="center">
  <img src="Images/Pipeline.svg" alt="Pipeline diagram: API, ingestion, bronze, cleaning, silver, preparation, gold, visualization"/>
</p>

# Pipeline Stages
The pipeline consists of the following stages:

 1. **Data Ingestion:** Downloads the daily COVID-19 data for each US state from the [COVID Tracking Project API](https://covidtracking.com/data/api) and saves it as received in the bronze table.

 2. **Data Cleaning:** Reads bronze, selects the columns used, converts dates and numbers, keeps missing values as null, and writes the silver table.

 3. **Data Preparation:** Reads silver and writes the gold table, with the cumulative cases and deaths of each state in each year. The source columns are running totals, so the pipeline takes the last value reported instead of summing the days.

 4. **Data Visualization:** Reads gold and uses the Folium library to draw an interactive map with the cases and deaths of each state in the most recent year.
<p align="center">
  <img src="https://github.com/jvcamacho1/Covid-Data-Pipeline/blob/main/Images/Mapa.jpg?raw=true" alt="Map of cumulative COVID-19 cases by US state"/>
</p>

# Tables
The tables use the Delta format and follow the medallion architecture. They are created in the `covid_usa` schema of the current catalog.

| Layer | Table | Content |
|---|---|---|
| Bronze | `covid_usa.bronze_daily_cases` | Data as received from the API, all columns as text |
| Silver | `covid_usa.silver_daily_cases` | Selected columns with the correct types |
| Gold | `covid_usa.gold_cases_by_state_year` | Cumulative cases and deaths by state and year |

# How to Use
To use this pipeline, follow these steps:

1. Import the repository into your Databricks workspace as a Git folder. You need permission to create a schema in the current catalog.
2. Install the `folium` library in the compute you will use, if it is not available.
3. Run the notebooks in the `Code` folder in order, from 1 to 4, or create a job with one task for each. `Full code` has all the stages in a single notebook.
4. View the final output in the data visualization stage, which displays an interactive map of COVID-19 infections in the USA.

# Conclusion
This COVID-19 data pipeline is a simple example of how to use Databricks to process and visualize data. It can be customized and adapted to work with different datasets and pipelines. We hope that this example serves as a starting point for your own data projects.



