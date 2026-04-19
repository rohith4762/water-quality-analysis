# Dataset

## water.csv

- **Source:** [Kaggle — Water Potability by Aditya Kadiwal](https://www.kaggle.com/datasets/adityakadiwal/water-potability)
- **Rows:** 3,276 water samples
- **Columns:** 10 (9 features + 1 target)
- **License:** CC0: Public Domain

## Features

| Column | Description | Unit |
|---|---|---|
| ph | pH value of water | 0–14 |
| Hardness | Water hardness (calcium/magnesium) | mg/L |
| Solids | Total dissolved solids | ppm |
| Chloramines | Amount of chloramines | ppm |
| Sulfate | Amount of sulfates dissolved | mg/L |
| Conductivity | Electrical conductivity | μS/cm |
| Organic_carbon | Amount of organic carbon | ppm |
| Trihalomethanes | Amount of trihalomethanes | μg/L |
| Turbidity | Measure of light-emitting property | NTU |
| Potability | Whether water is safe (1) or not (0) | Binary |

## Missing Values

| Column | Missing Count | Missing % |
|---|---|---|
| ph | 491 | 15.0% |
| Sulfate | 781 | 23.8% |
| Trihalomethanes | 162 | 4.9% |

Handled via **median imputation** before model training.
