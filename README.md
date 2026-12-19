# Cynaris ML Baseline

Building an end-to-end Machine Learning model from data preparation to evaluation.

## W1D3: Data Loading, Cleaning & Inspection

### What I Built
Python script `notebooks/day3_data_cleaning.py` to load, clean and inspect student scores data using NumPy + Pandas.

### Key Design Decisions
- Used Pandas DataFrame for tabular data, NumPy for fast math operations
- Filled missing Age with median (robust to outliers), scores with mean
- Removed duplicates to avoid double-counting
- Used broadcasting, slicing, boolean masking in NumPy

### How to Run
```bash
python notebooks/day3_data_cleaning.py
