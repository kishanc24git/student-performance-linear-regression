# Q1 – Student Performance Prediction (Linear Regression)

## Overview
Predicts a student's **final exam score** from study habits and prior performance using a Linear Regression model.

## Files
| File | Description |
|------|-------------|
| `ML_Q1_LRSP.ipynb` | Jupyter notebook with the full workflow |
| `student_performance_dataset.csv` | Dataset (columns: student_id, gender, study_time_hours, attendance_percent, sleep_hours, part_time_job, previous_grade, final_exam_score, final_grade) |

## Workflow
1. Import libraries and load the dataset
2. Check/drop missing values, drop `student_id`
3. Encode `gender`, `part_time_job`, `final_grade`
4. EDA: boxplot (outliers), scatter plot (study time vs score), correlation heatmap
5. Features: `study_time_hours`, `previous_grade`, `attendance_percent`, `sleep_hours`; Target: `final_exam_score`
6. 80/20 train-test split (`random_state=42`)
7. Train `LinearRegression`, predict, plot actual vs predicted
8. Evaluate with R², MSE, RMSE, MAE
9. Predict for a new student and write the conclusion

## Requirements
Python 3.8+, `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `jupyter`

```
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## How to run
Keep the notebook and CSV in the same folder, then run:
```
jupyter notebook ML_Q1_LRSP.ipynb
```
