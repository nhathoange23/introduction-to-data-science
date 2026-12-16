# Vietnam’s Role in the Global Rice Trade

This Introduction to Data Science course project examines milled rice imports reported in the FAOSTAT Detailed Trade Matrix from 2010 to 2024. It uses Python, pandas, and SQLite to summarize trade by importing market and year.

The project addresses three questions.

1. Which markets imported the most milled rice from Vietnam in 2024? Which relied on Vietnam for the largest share of their imports, and how would a 20% supply cut affect them?
2. Do linear regression and random forest forecast next year’s total imports more accurately than using the previous year’s volume?
3. Can the supplier mix of similar importing markets help recommend new suppliers?

## Run the notebook

Use Python 3.10 or later. In a terminal, run the following commands.

```bash
git clone https://github.com/nhathoange23/introduction-to-data-science.git
cd introduction-to-data-science
python -m pip install notebook pandas numpy matplotlib scikit-learn
python -m notebook Vietnam_Rice_Trade_FAOSTAT_EN.ipynb
```

In Jupyter, select the Python kernel for the environment where you installed the packages, then run all cells in order. Launch Jupyter from the repository root so the notebook can read the [included FAOSTAT CSV](Dataset/FAOSTAT_rice_milled_imports_2010_2024.csv).

## Project report

The English report describes the data, methods, findings, and limitations. Its appendix gives the estimated shortfall for each of the 92 markets that imported milled rice from Vietnam in 2024. [Read the report (PDF)](N23DCCN011.pdf).
