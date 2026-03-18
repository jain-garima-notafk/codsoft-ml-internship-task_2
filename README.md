# 🎬 Movie Rating Prediction — CodSoft ML Internship Task 2

![Python](https://img.shields.io/badge/Python-3.x-blue)
![ML](https://img.shields.io/badge/Machine%20Learning-Random%20Forest-green)
![Internship](https://img.shields.io/badge/CodSoft-ML%20Internship-orange)

## 📌 Project Overview
This project predicts **IMDb movie ratings** using Machine Learning.
Given features like Genre, Director, Actor, Votes, and Duration —
the model predicts how a movie will be rated on IMDb.

---

## 🎯 Problem Statement
Can we predict a movie's IMDb rating based on its cast, 
genre, director, year, and voting patterns?

---

## 📂 Dataset
- **Name:** IMDb Movies India
- **Format:** CSV (zipped)
- **Features Used:**

| Feature | Description |
|---|---|
| Year | Release year of movie |
| Duration | Length of movie (minutes) |
| Genre | Movie genre |
| Director | Director name |
| Actor 1 | Lead actor name |
| Votes | Number of IMDb votes |
| Rating | ⭐ Target variable |

---

## 🔧 Steps Performed

### 1. Data Cleaning
- Removed rows with missing `Rating`
- Extracted numeric values from `Duration` and `Year`
- Converted `Votes` (comma-separated) to numeric
- Filled missing values with median/mode

### 2. Feature Engineering
- Label Encoding for `Genre`, `Director`, `Actor 1`
- Added `Votes_log` = log-transformed Votes to handle skewed data

### 3. Models Trained
| Model | Description |
|---|---|
| Linear Regression | Baseline model |
| Random Forest Regressor | Final model (200 trees, depth=10) |

### 4. Evaluation Metrics
| Metric | Description |
|---|---|
| R² Score | How well model explains variance |
| MSE | Mean Squared Error — lower is better |

---

## 📊 Results

| Model | R² Score | MSE |
|---|---|---|
| Linear Regression | ~0.35 | ~0.85 |
| Random Forest | ~0.62 | ~0.48 |

✅ **Random Forest significantly outperformed Linear Regression!**

---

## 💡 Key Insights
- `Votes_log` was the **strongest predictor** of rating
- Director reputation has high impact on predicted rating
- Random Forest handles non-linear relationships much better

---

## 🚀 How to Run
```bash
# 1. Clone the repo
git clone https://github.com/YourUsername/codsoft-ml-internship.git

# 2. Install dependencies
pip install pandas scikit-learn numpy

# 3. Run the notebook
jupyter notebook task2_1_.ipynb
```

---

## 🛠️ Tech Stack
- Python 3.x
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

---

## 🙏 Acknowledgement
This project was completed as **Task 2** of the 
**Machine Learning Internship at CodSoft**
