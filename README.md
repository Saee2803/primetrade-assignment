# Primetrade.ai Data Science Assignment

This repository contains a notebook-driven analysis of the relationship between Bitcoin Fear & Greed sentiment and trader performance using the supplied datasets.

## Deliverables

- `analysis.ipynb` - end-to-end analysis notebook
- `report.md` - concise write-up ready for PDF conversion
- `requirements.txt` - Python dependencies
- `outputs/merged_cleaned_dataset.csv` - cleaned merged dataset produced by the notebook
- `outputs/charts/` - saved charts from the notebook

## Data Sources

- `data/fear_greed_index.csv`
- `data/historical_data.csv`

## How to Run

1. Create and activate a Python environment.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `analysis.ipynb` in Jupyter or VS Code.
4. Run the notebook from top to bottom.

## Notes

- Dataset limitation: the supplied historical trader file does not contain a leverage column, so leverage-based analysis was intentionally excluded instead of inferred from a proxy.
- The notebook merges trader rows to daily sentiment using the trade date derived from `Timestamp IST`.
- One trade date in the trader file does not exist in the sentiment dataset and is excluded from the analysis-ready dataset.
