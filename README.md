# Manufacturing Data Analysis with Python

This project analyses manufacturing production data to evaluate production line efficiency, downtime factors and detect inefficient operators

## Dataset

The [dataset](https://kaggle.com/datasets/agungpambudi/predict-manufacturing-downtime-performance-dataset/) for this project was sourced from [Kaggle](https://kaggle.com).

It contains data on productivity and downtime for a soda bottling line, detailing operator details, product information, start and end timestamps, and reasons for downtime for each production batch.

- `line-productivity.csv`: Details for each batch produced
- `products.csv`: Details for each product
- `line-downtime.csv`: Downtime in minutes by factor for each batch
- `downtime-factors.csv`: Details on each Downtime factor

## Tools Used:

- Python
- Pandas
- Matplotlib

## Key Insights

- What is the efficiency of the production line?
- Are there any operators with performance below expectations?
- What is/are the main causes of downtime?
- Do any specific operators face challenges with certain types of operational errors?

## Future Improvements

## Setup

Create and activate virtual environment
```PowerShell
python -m venv mda_env
.\.venv\Scripts\Activate
```
Install requirements
```PowerShell
pip install -r 'requirements.txt'
```