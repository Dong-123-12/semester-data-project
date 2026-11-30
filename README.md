# Attacking and Defensive Profiles in the Premier League
CISC7204 Data Science and Data Visualization, Class G, Team 02
University of Macau

## Research Question
This project compares all 20 clubs in the 2025–26 men’s English Premier League. It investigates what information the final season points table hides about teams’ attacking and defensive playing styles, even when different clubs finish with identical league points. We use match results, shots, home-and-away points, half-time scores, and player goal records for the analysis.

## Dataset Source and Usage Permission
Three open academic datasets are used in this project:
1. `season-2526.csv`: Full match fixtures, scores, shots and shot‑on‑target statistics, sourced from Football‑Data.co.uk via DataHub. Open for academic use.
2. `players_data‑2025_2026.csv`: Premier League player performance statistics from Kaggle. Licensed for non‑commercial educational research.
3. `team_analysis.csv`: Aggregated team summary statistics generated for cross‑checking results, created for this course project only.

All datasets are stored inside the `data/` folder.

## Methods
We perform a complete exploratory data analysis workflow in Python:
- Load, filter and clean match and player records
- Transform fixture‑level data into team‑oriented statistics
- Calculate attacking metrics (goals scored, shots, shots on target) and defensive metrics (goals conceded, clean sheets)
- Generate visualizations to compare teams that earned the same total points
- Compare statistical profiles to identify style differences behind equal points

## Visualizations
![Figure 1](./figures/Figure%201.png)
*Figure 1. Goals scored and conceded in each match for all 20 clubs, ordered by season points. Each box is 38 matches. The shaded clubs are the three equal‑point pairs. Source: DataHub (n.d.).*

![Figure 2](./figures/Figure%202.png)
*Figure 2. Cumulative distribution of goal margin by points band. Goal margin is goals scored minus goals conceded in one team‑match. At a margin x, the curve is the share of team‑matches in that band with a margin of at most x. Each fixture enters the pooled curves twice. Source: DataHub (n.d.).*


## Key Findings
Three pairs of clubs finished the season with exactly the same points:
| Points | Clubs |
| ---- | ---- |
| 53 | Brentford and Brighton |
| 52 | Chelsea and Fulham |
| 49 | Everton and Newcastle |

Although these teams share identical final points, their attacking output and defensive profiles are visibly different. League points alone are not enough to describe how a team actually plays.

## Limitations
This analysis only covers one single Premier League season. The patterns we observe cannot be generalized to other seasons. We do not account for confounding factors such as player injuries, suspensions, managerial changes or luck in individual matches, all of which can affect final results.

## Repository Structure
```text
semester-data-project/
├── README.md
├── cisc7204-Class-G-Team_02-SemesterProject_analysis.ipynb
├── requirements.txt
├── figures/
│   ├── Figure 1.png
│   └── Figure 2.png
└── data/
    ├── season-2526.csv
    ├── players_data-2025_2026.csv
    └── team_analysis.csv
```
## Reproduce the Analysis
1. Clone this repository to your local machine
2. Install required packages: `pip install -r requirements.txt`
3. Open `cisc7204-Class-G-Team_02-SemesterProject_analysis.ipynb` in Jupyter Notebook
4. Restart the kernel and run all cells sequentially.
Make sure the `data/` folder with CSV files sits in the same working directory as the notebook.
