# Manufacturing Data Analysis with Python

## Project Objective 

The goal of this project is to analyse manufacturing production and downtime data from a soda bottling line in order to evaluate operational efficiency, identify production bottlenecks, and detect operator-related performance issues using Python.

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

## Project Workflow

1. Data loading and inspection 
2. Data cleaning: datetime conversion 
3. Efficiency calculation
4. Operator performance analysis
5. Downtime factor analysis
6. Pareto bottleneck analysis
7. Operator related downtime analysis
8. Business recommendations

## Key Findings

- The production line operated at an average efficiency of 68%
- Five downtime factors accounted for the majority of production losses
- Certain operators consistently performed below average efficiency
- Operator-related downtime contributed significantly to overall downtime

### Operator Efficiency Comparison

![Operator Efficiency](images/operator-efficiency.png)

### Donwtime Pareto Analysis

![Downtime Pareto](images/downtime-pareto.png)


## Conclusion

This project demonstrates how Python can be applied to manufacturing operations analysis for process optimisation, downtime reduction, and performance monitoring.