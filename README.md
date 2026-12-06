# 🏏 IPL Data Analytics: A Data-Driven Study of Matches, Teams and Players (2008–2020)

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-3.x-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

An exploratory data analysis of **13 seasons of the Indian Premier League (2008–2020)**, using **816 matches** and **193,468 ball-by-ball records**. The project starts with the tournament as a whole and goes down to single players, ending with a one-page dashboard.

![IPL Dashboard](visuals/ipl_dashboard.png)

## 🎯 Questions this project answers

1. How big is the tournament, and how many matches were played in each season?
2. Do teams prefer to bat or field after winning the toss, and has this changed over time?
3. Does winning the toss really help to win the match?
4. Which teams won the most titles and the most matches?
5. Who are the best batsmen and bowlers, and how do they score or take wickets?
6. How does Virat Kohli score his runs, and how does he bat in different parts of an innings?
7. How has scoring in the IPL changed over the years?

## 🔑 Key findings

**The toss**

- Captains choose to **field first** 60.8% of the time, and over 80% of the time from 2016 to 2019.
- Winning the toss gives only a small edge: **51.5%** of toss winners won the match.

**The teams**

- **Mumbai Indians** are the most successful team: **5 titles** and **120 wins**.
- **Chennai Super Kings** have the best win percentage (**59.6%**) and were runners-up 5 times.
- **Royal Challengers Bangalore** reached 3 finals but never won the title.
- Teams chasing won **53.6%** of matches, and teams batting first won 44.8%.

**The batsmen**

- **V Kohli** is the top run scorer with **5,878 runs**. His 973 runs in 2016 is the best season in the data.
- Kohli scored more runs from **singles (1,919)** than from **sixes (1,212)**, and his strike rate rises from 114.7 in the powerplay to **191.1** in the death overs.
- **CH Gayle** hit the most sixes (**349**). **AB de Villiers** and **CH Gayle** have the most Player of the Match awards (23 and 22).

**The bowlers**

- **60.5%** of dismissals are caught.
- **SL Malinga** took the most wickets (**170**), and **Rashid Khan** has the best economy rate (**6.25**, minimum 1,000 balls).
- The 20th over has the highest run rate (11.1) and the most wickets.

**Scoring over time**

- The average first-innings score went from **150.3 (2009)** to **172.5 (2018)**, and sixes per match rose from about 9 to between 10.7 and 14.5.

## 📊 Selected charts

<p align="center">
  <img src="visuals/08_titles_and_runner_up.png" width="48%">
  <img src="visuals/06_toss_win_by_decision_and_season.png" width="48%">
</p>
<p align="center">
  <img src="visuals/10_wins_by_team_and_season.png" width="48%">
  <img src="visuals/16_kohli_runs_by_scoring_type.png" width="48%">
</p>

All 24 charts are saved in the [`visuals`](visuals) folder.

## 🧹 Data cleaning

- Converted `date` to a real date and created a `season` column.
- Made team names consistent (Delhi Daredevils → Delhi Capitals, Rising Pune Supergiants → Rising Pune Supergiant).
- Fixed venue and city names (Bangalore → Bengaluru, repeated stadium names) and filled 13 missing cities from the venue.
- Handled the 4 matches with no result (kept empty, excluded from win analysis).
- Filled 191 missing `bowling_team` values from the match's two teams.
- Checked a repeated delivery and kept it, because it is a real ball with a wrong ball number.

## 📁 Project structure

```
ipl-data-analysis-2008-2020/
├── data/
│   ├── IPL_Matches_2008-2020.csv
│   └── IPL_Ball-by-Ball_2008-2020.csv
├── notebooks/
│   └── ipl_data_analysis.ipynb
├── visuals/                  # all charts and the dashboard
├── requirements.txt
├── LICENSE
└── README.md
```

## 🗂️ Datasets

| File                             | Rows    | What it has                                                        |
| -------------------------------- | ------- | ------------------------------------------------------------------ |
| `IPL_Matches_2008-2020.csv`      | 816     | One row per match: teams, venue, toss, winner, player of the match |
| `IPL_Ball-by-Ball_2008-2020.csv` | 193,468 | One row per ball: batsman, bowler, runs, extras, wickets           |

## 🛠️ Tools

Python, pandas, NumPy, Matplotlib, Seaborn, JupyterLab

## ▶️ How to run

```
git clone https://github.com/ualiurrahat/ipl-data-analysis-2008-2020.git
cd ipl-data-analysis-2008-2020
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

On macOS or Linux, use `source venv/bin/activate` instead of `venv\Scripts\activate`.

Then open `notebooks/ipl_data_analysis.ipynb` and choose **Kernel → Restart Kernel and Run All Cells**. The charts and the dashboard are saved into the `visuals` folder.

## ⚠️ Limitations

- The data stops in 2020.
- The season is the calendar year (the 2020 season was played in the UAE).
- Delhi Daredevils and Delhi Capitals are treated as one team.
- The last match of each season is used as the final.
- The toss and chasing results show a connection, not a proven cause.

## 🚀 Future work

- Predict the match winner from the toss, venue and teams.
- Add more recent seasons.
- Compare home and away performance.
- Study batsman versus bowler match-ups.

## 👤 Author

**Md. Ualiur Rahman Rahat**
GitHub: [@ualiurrahat](https://github.com/ualiurrahat)

## 🙏 Acknowledgements

The datasets and the idea of the project come from a data analysis course by Shan Singh. I rebuilt the analysis from scratch and extended it with data cleaning, new sections, saved charts and a dashboard.

## 📄 License

This project is licensed under the MIT License.
