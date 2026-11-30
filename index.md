# Tang Chi In

I am Tang Chi In (MC660146), an MSc student at the University of Macau. This is my portfolio for CISC7204 Data Science and Data Visualization. The project is Class G, Team 02: attacking and defensive profiles in the 2025/26 men's Premier League, and the clubs that finished on the same points.

**Status:** completed

## Technical skills

Python, pandas, NumPy, matplotlib, seaborn, and Jupyter. The team notebook also uses empiricaldist for probability mass functions and cumulative distributions, SciPy, scikit-learn, and Cartopy for the ground map. The habit I had to learn was to name the denominator before quoting a share, and to check a join before trusting it.

## Research question

How do match scores, home and away points, half-time state, and player-goal concentration vary across the 2025/26 Premier League, and how do those profiles differ when two clubs finish on the same calculated points?

The question has two parts. The first describes all 20 clubs. The second asks whether equal points already mean an equal profile. They do not.

Points are calculated as 3 for a win and 1 for a draw, with no administrative deduction. Of 190 unordered club pairs, three have a gap of zero:

| Pair | Points | What is not shared |
| --- | --- | --- |
| Brentford and Brighton | 53 | Shot volume, goals conceded, and who scored |
| Chelsea and Fulham | 52 | Goal difference, and the home and away split |
| Everton and Newcastle | 49 | Where the points were taken |

Brentford and Brighton are the only pair that also shares the win-draw-loss line: 14 wins, 11 draws, and 13 losses. That common record still does not describe the same season.

## Data

| File | Rows used | Source |
| --- | --- | --- |
| Fixture file | 380 matches, 15 August 2025 to 24 May 2026, expanded to 760 team-match rows | [DataHub](https://datahub.io/football/english-premier-league), from [Football-Data](https://www.football-data.co.uk/) |
| Player file | 551 Premier League player-club rows, kept from 2,839 rows in five leagues | [Hubert Sidorowicz, Kaggle](https://www.kaggle.com/datasets/hubertsidorowicz/football-players-stats-2025-2026) |
| Club summary | 20 clubs, used only as a check | Team 02, from the earlier Assignment 01 summary |

The raw CSV files are not edited. A correction belongs in the notebook. Club names in the player file are mapped onto the fixture names before any join. `Leeds United` becomes `Leeds`, `Manchester City` becomes `Man City`, and the same rule covers Manchester United, Newcastle, Nottingham Forest, Tottenham, and West Ham.

## Same points, different goal difference

Calculated points run from Wolves on 20 to Arsenal on 85. Arsenal's goal difference is +44. Wolves are at −41. Inside the three level pairs the sign is not even shared.

![Season points against goal difference for all 20 clubs. Rings mark the three pairs that finished level.](assets/points_goal_difference.png)

Chelsea finish on 52 points with a goal difference of +6 (58 scored, 52 conceded). Fulham finish on the same 52 points at −4 (47 scored, 51 conceded). Brentford are at +3 and Brighton at +6, even though both are 14–11–13. Everton are at −3 and Newcastle at −2. Goal difference is not a second copy of the points column.

## Same points, different venues

Every club played 19 home and 19 away matches, so home points plus away points equals the season total. The split is not the same inside a pair.

![Home and away points for the six clubs that finished level.](assets/home_away_points.png)

| Club | Points | Home | Away | Goals for | Goals against |
| --- | --- | --- | --- | --- | --- |
| Brentford | 53 | 32 | 21 | 55 | 52 |
| Brighton | 53 | 33 | 20 | 52 | 46 |
| Chelsea | 52 | 26 | 26 | 58 | 52 |
| Fulham | 52 | 35 | 17 | 47 | 51 |
| Everton | 49 | 23 | 26 | 47 | 50 |
| Newcastle | 49 | 32 | 17 | 53 | 55 |

Everton is the only one of the six with more points away than at home. Fulham took 35 at home and 17 away. Chelsea took 26 at each ground. The figure records where the points were taken. It does not estimate a home advantage.

Half-time state splits the same totals again. Brighton collected 13 points from 15 matches in which it was trailing at half-time. Brentford collected 3 points from 11 such matches: 1 win and 10 losses. The two clubs on 53 points did not collect those points in the same match state.

## Shots are not the same thing as goals

Brighton averaged 13.03 shots per match and Brentford 10.66, yet Brentford scored 55 goals to Brighton's 52. Brentford's 55 goals from 405 shots are 0.136 goals per shot, the highest of the 20 clubs. Brighton, from 495 shots and 52 goals, are at 0.105.

Shot accuracy does not explain that gap. Brentford put 0.363 of shots on target and Brighton 0.356. Fulham's accuracy, 0.287, is the lowest in the league, and Fulham's 0.098 goals per shot are the lowest of the six. Team goals include penalties and opponent own goals, so the rate is not a measure of open-play finishing.

## What I did

I worked on the player file with the rest of Team 02. I kept the Premier League rows, standardised the club names so they matched the fixture file, and calculated scorer shares with goals credited to that club's players as the denominator.

Igor Thiago scored 22 of Brentford's 53 player-attributed goals, 41.5 percent. All 8 of Brentford's penalty goals are his. With those penalties removed from both the numerator and the denominator, the share is 14 of 45, or 31.1 percent. The top three Brentford scorers account for 37 of 53, or 69.8 percent. Brighton's top three account for 22 of 51, or 43.1 percent. Brighton had 19 scorers. The league median is 14, so Brentford is below that median and Brighton is above it.

A wrong name in the map would move goals onto another club, and the percentage would still look exact. That is why the map is checked before the join.

The notebook also checks the rebuilt match totals against the Assignment 01 club summary: 12 fields for each of 20 clubs, 240 comparisons, and 0 mismatches. Fixture goals are 1,045. Player-attributed goals are 1,005. The gap of 40 equals the own goals on the retained rows. Those two goal totals are not interchangeable.

## Limitation

The comparisons describe this season. They do not show why a club finished where it did, and they do not say what the next season would do. None of the pair gaps is adjusted for opponent strength. A shared points total can hide a different record, a different home and away split, and a different concentration of the goals.

## Project repository

The notebook, the three CSV files, the requirements file, and both charts are in [data-science-project](https://github.com/leotci/data-science-project). Run it from that folder, with `Datasets/` beside the notebook. `python make_figures.py` redraws the two charts on this page.
