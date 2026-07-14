# Data Cleaning & Preprocessing — Superstore Dataset

This repository contains the goal to clean and preprocess a raw sales dataset to prepare it for further analysis.

## 📌 Task Objective
- Import the dataset and inspect its structure
- Identify missing values, duplicates, and inconsistent entries
- Handle missing values, remove duplicates, and correct data types
- Save the cleaned dataset for future use

## 🛠️ Tools Used
- Python
- Pandas
- NumPy
- Jupyter Notebook (VS Code)

## 🔍 What Was Done
1. Loaded the raw `Superstore.csv` dataset and inspected structure using `.shape`, `.info()`
2. Identified 11 missing values in the **Postal Code** column (all from Burlington, Vermont) and filled them with the correct postal code
3. Checked for duplicate rows — none were found
4. Converted `Order Date` and `Ship Date` columns from text to proper datetime format
5. Verified all categorical columns (Ship Mode, Segment, Region) for inconsistent entries — data was clean
6. Exported the cleaned dataset as `Superstore_cleaned.csv`

## 📁 Files
| File | Description |
|------|-------------|
| `cleaning.ipynb` | Jupyter notebook with the full data cleaning process |
| `datasets/Superstore.csv` | Original raw dataset |
| `datasets/Superstore_cleaned.csv` | Final cleaned dataset |

## 👤 Author
**Nikhil Pandey**
[GitHub](https://github.com/buildsbynikhil) • [LinkedIn](https://linkedin.com/in/nikhilypandey)
