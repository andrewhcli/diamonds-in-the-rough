# Finding undervalued recruits for UC San Diego basketball

UC San Diego was the newest Division I program in the Big West, so it couldn't win recruiting battles on name or brand. The coaches asked a student team a practical question. Which stats separate the players who succeed in this conference? With that answer, the staff could find developmental players that bigger programs pass over, and spend scholarships where they'll pay off.

This repo is the first phase of that work, done in spring 2021 for DSC 198 (Performance Analysis and Sports Science) at UC San Diego. It studies UCSD's own players and the top Big West teams to learn what playing time and winning depend on. Linking high school stats to college success was the next phase.

This is a fork of [uc-san-diego-athletics/DSC198-PASS-Basketball-TalentID-Project](https://github.com/uc-san-diego-athletics/DSC198-PASS-Basketball-TalentID-Project).

## What we found

- **Scoring volume explains most of the difference between UCSD players.** In a principal component analysis of season totals, the first component holds 61% of the variance. Points, field goals and free throws weigh most on it.
- **A player's three-point percentage doesn't track team winning.** Across UCSD player seasons, the correlation between 3P% and the team's overall win percentage is about 0 (r = -0.004).
- **Many box score stats measure the same thing.** A variance inflation check on the advanced stats showed heavy overlap between TS%, eFG% and PER. We dropped the redundant columns before modeling playing time.

These are early, exploratory results from small samples: 14 to 67 player seasons, depending on the notebook.

## Notebooks

| Notebook | What it does |
| --- | --- |
| `rosterEDA.ipynb` | Cleans UCSD per-game and advanced stats, checks for overlapping stats, and regresses minutes played on each stat. |
| `Team_Success.ipynb` | Regresses team win percentage on player stats and runs PCA on team stat lines. |
| `Principal Component Analysis.ipynb` | Runs PCA on UCSD players' per-36-minute and season-total stats, grouped by minutes played. |
| `Top5Viz.ipynb` | Compares UCSD with the top five Big West teams, and with its own opponents, stat by stat. |

## Data

`data/` holds UCSD per-game and advanced stats from Sports Reference, and season-by-season player stats with the team's conference and overall win percentages.

Two notebooks read files that were never committed. `Principal Component Analysis.ipynb` reads `UCSD_Basketball_Stats.csv`, and `Top5Viz.ipynb` reads `top5bigwest.csv`. Their saved outputs still show the results, but they won't rerun without those files.

The project plan also named MaxPreps for high school stats, and Synergy and HoopsIQ for advanced metrics, for the next phase.

## Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels patsy scipy jupyter
jupyter notebook
```

## Team

Andrew Li, Jeffrey Lau, Pravar Bhandari and Ted Feng, with Clint Allard of UC San Diego Athletics as the domain expert.
