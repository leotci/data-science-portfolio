# Tang Chi In

I am Tang Chi In (MC660146), an MSc student at the University of Macau in CISC7204 Data Science and Data Visualization, Class G. Before this degree I completed a BSc in Mathematics and Statistics at Lancaster University. I work as an Assistant Manager at Min Xin Insurance.

The files on this page are the published 2025/26 Premier League match file and player file. Employer records are not in this repository.

**Project status:** completed

## About

The Lancaster degree is where the checks on this page come from. A rate is a fraction, so the denominator has to be named before the percentage is. A comparison of home and away belongs inside the same fixture, not across two unrelated averages. A chart can show that two clubs finished level. It cannot say why.

At Macau the same habit went into three pieces of work. Assignment 01 asked how attacking and defensive records relate to league points. Assignment 02, written with Chen Iat Hong, asked what is left when two clubs have the same calculated points. Class G Team 02 carried that second question through the full season.

## Technical skills

**Statistics.** Rates and shares. Goals per 90, so minutes played do not pretend to be equal. A paired difference, home minus away, inside one fixture. In Assignment 01 that difference is tested for three attacking metrics, and a Holm correction is applied because the three tests are a set. The team notebook also uses empiricaldist for a probability mass function and a cumulative distribution.

**Data.** Python, pandas, NumPy, and Jupyter. The player file starts at 2,839 rows across five leagues. I keep the 551 Premier League rows. Club names are mapped onto the fixture names before any join: `Leeds United` to `Leeds`, `Manchester City` to `Man City`, and the same rule for Manchester United, Newcastle, Nottingham Forest, Tottenham, and West Ham.

**Visualisation.** matplotlib and seaborn. The two charts below are redrawn by `make_figures.py`. The team notebook also imports SciPy, scikit-learn, and Cartopy. The ground map needs a one-time download of Natural Earth, so it stays in the notebook.

## How I check a number

1. Write the question as a comparison someone else can recompute.
2. Name the denominator and the join key before calculating a share.
3. Say what the number does not answer.

One check is small enough to repeat here. Fixture goals in the season are 1,045. Goals credited to players are 1,005. The gap is 40, the same as the own-goal count on the retained rows. Those two totals are not interchangeable. A second check rebuilds the match totals against the Assignment 01 club summary: 12 fields for each of 20 clubs, 240 comparisons, 0 mismatches.

## Project

**Attacking and defensive profiles in the 2025/26 Premier League, and the clubs that finished on the same points.**

How do match scores, home and away points, half-time state, and player-goal concentration vary across the league, and how do those profiles differ when two clubs finish on the same calculated points?

The question has two parts. The first describes all 20 clubs. The second asks whether equal points already mean an equal profile. They do not.

Points are 3 for a win and 1 for a draw, with no administrative deduction. Of 190 unordered club pairs, three have a gap of zero.

| Pair | Points | What is not shared |
| --- | --- | --- |
| Brentford and Brighton | 53 | Shot volume, goals conceded, and who scored |
| Chelsea and Fulham | 52 | Goal difference, and the home and away split |
| Everton and Newcastle | 49 | Where the points were taken |

Brentford and Brighton are the only pair that also shares the win-draw-loss line: 14 wins, 11 draws, and 13 losses. That common record still does not describe the same season.

### Data

| File | Rows used | Source |
| --- | --- | --- |
| Fixture file | 380 matches, 15 August 2025 to 24 May 2026, expanded to 760 team-match rows | [DataHub](https://datahub.io/football/english-premier-league), from [Football-Data](https://www.football-data.co.uk/) |
| Player file | 551 Premier League player-club rows, kept from 2,839 rows in five leagues | [Hubert Sidorowicz, Kaggle](https://www.kaggle.com/datasets/hubertsidorowicz/football-players-stats-2025-2026) |
| Club summary | 20 clubs, used only as a check | Team 02, from the Assignment 01 summary |

The raw CSV files are not edited. A correction belongs in the notebook.

### Same points, different goal difference

Calculated points run from Wolves on 20 to Arsenal on 85. Arsenal's goal difference is +44. Wolves are at −41. Inside the three level pairs the sign is not even shared.

![Season points against goal difference for all 20 clubs. Rings mark the three pairs that finished level.](assets/points_goal_difference.png)

Chelsea finish on 52 points with a goal difference of +6 (58 scored, 52 conceded). Fulham finish on the same 52 points at −4 (47 scored, 51 conceded). Brentford are at +3 and Brighton at +6, even though both are 14–11–13. Everton are at −3 and Newcastle at −2. Goal difference is not a second copy of the points column.

### Same points, different venues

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

### Shots are not the same thing as goals

Brighton averaged 13.03 shots per match and Brentford 10.66, yet Brentford scored 55 goals to Brighton's 52. Brentford's 55 goals from 405 shots are 0.136 goals per shot, the highest of the 20 clubs. Brighton, from 495 shots and 52 goals, are at 0.105.

Shot accuracy does not explain that gap. Brentford put 0.363 of shots on target and Brighton 0.356. Fulham's accuracy, 0.287, is the lowest in the league, and Fulham's 0.098 goals per shot are the lowest of the six. Team goals include penalties and opponent own goals, so the rate is not a measure of open-play finishing.

### My part of the team work

I kept the Premier League rows in the player file, standardised the club names so they matched the fixture file, and calculated scorer shares with goals credited to that club's players as the denominator.

Igor Thiago scored 22 of Brentford's 53 player-attributed goals, 41.5 percent. All 8 of Brentford's penalty goals are his. With those penalties removed from both the numerator and the denominator, the share is 14 of 45, or 31.1 percent. The top three Brentford scorers account for 37 of 53, or 69.8 percent. Brighton's top three account for 22 of 51, or 43.1 percent. Brighton had 19 scorers. The league median is 14, so Brentford is below that median and Brighton is above it.

A wrong name in the map would move goals onto another club, and the percentage would still look exact. The map is checked before the join.

### Limitation

The comparisons describe this season. They do not show why a club finished where it did, and they do not say what the next season would do. None of the pair gaps is adjusted for opponent strength. A shared points total can hide a different record, a different home and away split, and a different concentration of the goals.

## Repositories

The notebook, the three CSV files, `requirements.txt`, and both charts are in [data-science-project](https://github.com/leotci/data-science-project). Run it from that folder, with `Datasets/` beside the notebook. `python make_figures.py` redraws the two charts on this page.

The pair assignments are in [cisc7204-pair-assignments](https://github.com/leotci/cisc7204-pair-assignments). Assignment 01 is the preliminary proposal and the notebook that relates attack and defence to points, including the paired home-and-away tests. Assignment 02 is the Pair 03 revision on clubs with equal points.
