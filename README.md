# Weekend Getaway Ranker 🧳

This project recommends the best weekend destinations from a selected Source City
in India. The ranking is based on Distance, User Rating, and Popularity Index.


## Project Objective

Given a Source City as input, the algorithm:

1️⃣ Filters nearby destinations suitable for short trips  
2️⃣ Scores them based on:
- Distance (closer = better)
- Rating (higher = better)
- Popularity Index (higher = better)

3️⃣ Returns Top Ranked Weekend Getaways

---

## 📂 Dataset Used

File: Top Indian Places to Visit.csv

Important Columns:

- City
- Destination
- Distance_km
- Rating
- Popularity_Index

---

## 🧮 Ranking Formula

Final Score is calculated using weighted scoring:

Score =
(0.4 × Rating)
+ (0.3 × Popularity Index)
− (0.3 × Normalized Distance)

Shorter distance → higher rank  
Higher rating → higher rank  
More popular → higher rank

---

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn

---

## 📦 Installation

Install requirements:

pip install -r requirements.txt

---

## ▶️ How to Run

### Option 1 — Notebook

1. Open weekend_getaway_ranker.ipynb
2. Run all cells
3. Call:

rank_weekend_destinations("Mumbai")

---

### Option 2 — Python Script

python ranker.py --city "Mumbai"

---

## 🧾 Sample Outputs (Required)

Sample result files are included in:

sample_outputs/

Generated for:

- Mumbai
- Delhi
- Bangalore

Each file contains — Rank, Distance, Rating, Popularity, Score.

---

## 📁 Project Structure

weekend-getaway-ranker/
 ├── weekend_getaway_ranker.ipynb / ranker.py
 ├── Top Indian Places to Visit.csv
 ├── sample_outputs/
 ├── requirements.txt
 └── README.md

---

## 📝 Notes

- Distance is normalized before scoring
- Weights can be tuned based on use-case
- More cities and destinations may be added

