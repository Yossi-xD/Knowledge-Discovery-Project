# Methods in Knowledge Discovery: Project

KDD process on the Kaggle dataset *Student Habits vs Academic Performance* (1,000 students).

**Question:** can a student's daily habits predict whether their exam performance is Low (<60), Medium (60-80) or High (>=80)?

## Files

| File | Description |
|---|---|
| `student_habits_performance.csv` | The dataset, used by both parts |

### Part 1

| File | Description |
|---|---|
| `Part 1/KDD_Project_Part1.ipynb` | The full KDD process (selection, cleaning, transformation, classification with a decision tree and Naive Bayes, K-means clustering), with the code, charts and answers |
| `Part 1/KDD_Project_Part1.docx` | The same results as a report without code (Hebrew) |
| `Part 1/KDD_Project_Part1_EN.docx` | The report in English |
| `Part 1/פרויקט חלק 1.pdf` | The assignment |

### Part 2

| File | Description |
|---|---|
| `Part 2/KDD_Project_Part2.ipynb` | Classification with a neural network (12-7-3, back-propagation) and density-based clustering (DBSCAN) on the clean data of Part 1, with the code, charts and answers |
| `Part 2/KDD_Project_Part2.docx` | The same results as a report without code (Hebrew): the file to submit |
| `Part 2/פרויקט חלק 2  כולל הנחיות להצגת הפרויקט.pdf` | The assignment, with the guidelines for presenting the project |
| `Part 2/רשימת שיבוץ מצגות.docx` | The presentation schedule |

## Running

Open a notebook in Jupyter or Google Colab and run all cells. `student_habits_performance.csv` must be next to the notebook or, for Part 2, in the folder above it (in Colab, upload it to the session files).
Requires `numpy`, `pandas`, `matplotlib` and `scikit-learn`. Part 2 takes about 3 minutes.
