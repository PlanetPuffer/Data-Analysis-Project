# Data Analysis Project

A terminal application that merges ten global socio-economic and technology datasets with pandas and plots country trends with Matplotlib.

Group project for ENSF 692 (Spring 2024) by Bo Zheng Ma, Rick Zhang and Warisa Khaophong. The assignment specification is in [Project README](Project%20README); the written report ([ENSF692 Report.pdf](ENSF692%20Report.pdf)) and slides ([ENSF692 Project.pptx](ENSF692%20Project.pptx)) are in this repository.

## What it does

1. Imports ten country-by-year CSV files from `src/` (cell phones, coal consumption, electricity generation, inflation, daily income, life expectancy, internet users, population, residential electricity use, and inflation-adjusted GDP). Values written as `3.28M` or `12k` are converted to numbers.
2. Reshapes each file to a `(country, year)` index, merges them into one DataFrame, and saves it to `output/df_merged.csv`.
3. Adds derived columns: GDP per capita, internet penetration rate, residential electricity per capita, and cell phones per capita.
4. Prints summary statistics for the whole dataset, then asks you to choose a topic and a country: Life Quality, Economy, Energy, Technology or Digital Infrastructure.
5. For that topic and country, prints aggregate statistics, writes a pivot table CSV to `output/`, offers to plot and save the figure (optional, the program asks first), and exports the full dataset with the added columns to `output/df_export.csv`.

Invalid input is caught and re-prompted.

## Tech stack

Python, pandas, NumPy, Matplotlib.

## Running it

```bash
pip install -r requirements.txt
python 692Project.py
```

Run it from the repository root so the relative `src/` and `output/` paths resolve. At the first prompt choose to re-import the CSV files, or reuse the saved `output/df_merged.csv` to save time. If you choose to plot, close the plot window to continue.

## Project structure

```
692Project.py      main program: import, merge, user prompts, analysis
ImportCSV.py       CSV cleaning and reshaping into (country, year) frames
plotGraphs.py      pivot tables and Matplotlib plots per topic
src/               input datasets
output/            merged data, pivot tables and sample plot
execution_sample/  screenshots of a sample run
```

## Sample run

![Sample run 1](execution_sample/execution_1.PNG)
![Sample run 2](execution_sample/execution_2.PNG)
![Sample run 3](execution_sample/execution_3.PNG)
![Sample run 4](execution_sample/execution_4.PNG)

Sample plot for the Philippines economy topic: [output/economy_philippines_grouped.png](output/economy_philippines_grouped.png)
