# 🏏 IPL Data Analysis

A beginner-friendly exploratory data analysis (EDA) project on Indian Premier League (IPL) match data using Python, Pandas, and Seaborn/Matplotlib.

## 📌 Overview

This notebook (`IPLDATAANALYSYS.ipynb`) walks through loading IPL match data and performing exploratory analysis to uncover trends such as the most successful teams, toss-winning patterns, and top-performing players across seasons.

## 📂 Dataset

The notebook expects a `matches.csv` file (IPL match-level data) in the same directory. This file typically includes columns such as:

- `season` — the IPL season/year
- `team1`, `team2` — teams that played the match
- `winner` — the winning team
- `toss_winner` — the team that won the toss
- `player_of_match` — the player awarded Player of the Match

> **Note:** The dataset itself is not included in this repo. You can source a similar IPL matches dataset from [Kaggle](https://www.kaggle.com/datasets) (search "IPL matches dataset") and place it in the project root as `matches.csv`.

## 🛠️ Tech Stack

- **Python 3**
- **Pandas** — data loading and manipulation
- **NumPy** — numerical operations
- **Matplotlib** — plotting
- **Seaborn** — statistical visualizations

## 🔍 What's Inside

The notebook is organized into the following sections:

1. **Load Dataset** — Reads `matches.csv` into a Pandas DataFrame.
2. **Dataset Overview** — Inspects the data using `.head()`, `.tail()`, `.shape`, `.info()`, `.columns`, `.describe()`, `.dtypes`, missing value counts (`.isnull().sum()`), and duplicate checks (`.duplicated().sum()`).
3. **Seasons Analysis** — Lists all unique IPL seasons present in the data.
4. **Teams Analysis** — Extracts and counts all unique teams that have participated.
5. **Matches per Season** — Bar chart showing the number of matches played each season.
6. **Most Successful Teams** — Bar chart ranking teams by total match wins.
7. **Toss Winner Analysis** — Bar chart showing toss wins by team.
8. **Top 10 Players** — Bar chart of the top 10 players by number of "Player of the Match" awards.

## 🚀 Getting Started

### Prerequisites

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Running the Notebook

1. Clone this repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```
2. Place your `matches.csv` dataset in the project root.
3. Launch Jupyter:
   ```bash
   jupyter notebook IPLDATAANALYSYS.ipynb
   ```
4. Run all cells to reproduce the analysis and visualizations.

## 📊 Sample Insights

Running the notebook will help answer questions like:
- Which team has won the most IPL matches overall?
- Which team tends to win the toss most often?
- Who are the top 10 Player of the Match award winners?
- How many matches were played each season?

## 🤝 Contributing

Feel free to fork this repo, add more analysis (e.g., venue-wise trends, win margins, or head-to-head team comparisons), and submit a pull request.

## 📄 License

This project is open source and available for personal or educational use.
