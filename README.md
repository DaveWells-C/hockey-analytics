## Day 11 of learning: Anaheim Ducks Expected Goals Analysis (`pandas` & `matplotlib`)

Using season skater data from MoneyPuck, this analysis filters for Anaheim Ducks skaters across all situations, calculates **Goals Above Expected (Actual Goals - xG)**, and visualizes player finishing performance.

### Top 10 Skaters in Expected Goals (xG)
![Anaheim Ducks Top 10 Expected Goals](ducks_top10_xg.png)

### Goals Above Expected (Actual Goals − xG)
![Anaheim Ducks Goals Above Expected](ducks_goals_above_expected.png)



Finished a Week 1 of learning hockey analytics
learned to: Create variables, lists, loops and dictionaries
made a play by play shot & xG event filter
made a reusable Hockey Analytics Function(P/GP, Goals Above Expected, and Game Summary)


![Anaheim Ducks Top 8 Point Leaders](ducks_top8_points.png)


# 🏒 NHL Hockey Analytics with Python & pandas

A hands-on data analytics portfolio built in **Python**, **Google Colab**, and **pandas** using live data from the official NHL Stats API (`https://nhle.com`). Focused primarily on the **Anaheim Ducks (`ANA`)** and the **Pacific Division** during the 2026–27 NHL season.

---

##  12/17/26 Updated Contents

* **`lesson_3_ducks_live_api_pandas.ipynb`** — Fetches live 2026–27 Anaheim Ducks skater stats, filters by shot volume, calculates shooting percentages, and groups production by skater position (`C`, `L`, `R`, `D`).
* **`lesson_4_ducks_vs_sharks_comparison.ipynb`** — Introduces a reusable `get_team_skaters(team_code)` API function to combine live Anaheim Ducks (`ANA`) and San Jose Sharks (`SJS`) rosters into a single DataFrame for head-to-head offense and positional comparisons.
* **`lesson_5_pacific_division_analysis.ipynb`** — Scales the reusable skater function across all 8 Pacific Division teams (`ANA`, `CGY`, `EDM`, `LAK`, `SEA`, `SJS`, `VAN`, `VGK`) using loops and `.extend()` to rank division-wide team offense and top scorers.
* **`lesson_6_pacific_division_goalies.ipynb`** — Extracts live goalie stats across all 8 Pacific Division teams, formats save percentage and goals-against average (GAA), filters for regulars (`GP >= 5`), and ranks division netminders.
* **`lesson_7_ducks_schedule_and_results.ipynb`** — Pulls the live 2026–27 Anaheim Ducks season schedule and separates completed games (`FINAL`/`OFF`) from upcoming matchups (`FUT`).
* **`lesson_8_nhl_live_standings.ipynb`** — Connects to the live NHL standings endpoint across all 32 teams, filters for the Pacific Division, calculates Points Percentage (`PTS_Pct`), and ranks division standings.
* **`lesson_9_ducks_home_vs_road_splits.ipynb`** — Extracts and compares Anaheim Ducks home vs. road games played, wins, losses, overtime losses, points, goal differential, and points percentage.

---

## 🛠️ Tools & Skills Used

* **Python 3** (Dictionaries, safe `.get()` nested lookups, lists, `.append()` vs. `.extend()`, `for` loops, `if` conditionals, and reusable `def` functions)
* **REST APIs (`requests`)** (Fetching and parsing live JSON responses from NHL API endpoints)
* **Data Analysis (`pandas`)** (DataFrames, row filtering with `.copy()`, calculated columns, `.groupby()` aggregations, and `.sort_values()`)
* **Workflow** (Built in Google Colab and version-controlled in GitHub)
