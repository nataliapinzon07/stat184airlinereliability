# Are Budget Airlines Really Less Reliable?

STAT 184: Introduction to R — Fall 2026

## Author

Natalia Pinzon (Individual Project)

## Research Question

Are budget airlines more likely to experience flight delays and cancellations than traditional airlines?

## Data Source

Bureau of Transportation Statistics (BTS), Marketing Carrier On-Time Performance.

https://www.transtats.bts.gov/

The datasets contain domestic U.S. flight records from January through March.

## Project Plan

1. Import the three monthly flight datasets.
2. Filter the data to include six selected airlines.
3. Classify airlines as budget or traditional.
4. Randomly sample 500 flights from each airline category per month.
5. Combine the monthly samples.
6. Join airline information using carrier codes.
7. Check for missing values and summarize the data.
8. Create tables and visualizations.
9. Conduct hypothesis tests to compare airline reliability.
10. Interpret the results and discuss limitations.

## Repository Files

- `report.qmd`: Quarto report containing code and analysis.
- `report.html`: Rendered HTML report.
- `report.docx`: Rendered Word report.
- `data/raw/`: Original flight datasets.
- `ai-logs/`: Documentation of AI assistance.

## How to Render the Report

1. Clone this repository.
2. Open the project in RStudio.
3. Install the tidyverse package if necessary.
4. Open report.qmd.
5. Restart R and click Render.

## AI Use

ChatGPT was used to assist with project planning, R programming, debugging, statistical interpretation, and report organization.