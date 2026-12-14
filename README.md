# NFL-Predictor

** [Launch the Live Interactive Dashboard](https://nfl-predictor-prem.streamlit.app/)**

An automated weekly NFL prediction engine that forecasts **game winners**, **player yardage & receptions**, and **anytime touchdown probabilities** every Sunday morning before kickoff and grades its own accuracy every Tuesday after Monday Night Football.

Instead of relying on static season averages or manual spreadsheets, the system automatically gathers fresh play-by-play data, checks real-time Sunday morning injury reports, and publishes updated predictions straight to this repository and the live web app.

---

## What It Predicts Each Week

* **Game Win Probabilities:** Calculates each team's chance of winning across every kickoff window (`Thu Night`, `Sun 1:00 PM`, `Sun 4:00 PM`, `Sun Night`, `Mon Night`) based on dynamic team power ratings, recent offensive/defensive efficiency, rest days, home-field advantage, and starting QB injury status.
* **Player Yardage, Receptions & Boom Ceilings:** Projects expected **receiving yards** (WR/TE/RB), **receptions** (RB), **passing yards** (QB), and **rushing yards** (RB), alongside a **75th-percentile ceiling** showing what a player can hit when game script breaks their way.
* **Anytime Touchdown Odds:** Estimates each skill player's probability of scoring a touchdown (plus fair implied American odds) using red-zone touches, goal-line carries, and Vegas team scoring expectations.

---

## How It Works (Without the Jargon)

1. **Strips Out "Garbage Time":** Only evaluates competitive plays (when win probability is between 5% and 95%) so late-game blowout stats don't skew team strength.
2. **Weights Recent Form Higher:** Uses exponentially weighted rolling averages that prioritize how a team or player has performed over the last few weeks rather than months ago.
3. **Checks Live Sunday Morning Injuries:** Queries ESPN's live injury feed right before kickoff so inactive players are removed and starting QB injuries are factored in.
4. **Runs Hands-Free Every Sunday & Tuesday:** Powered by **GitHub Actions**, the pipeline generates fresh predictions every Sunday morning (`11:40 AM EST`), archives weekly snapshots, and grades completed box scores every Tuesday morning (`9:00 AM EST`) to track cumulative season accuracy.

---

## Where to See the Latest Predictions

<!-- LIVE_PICKS_START -->
*Last automatically updated: **2026-12-14 06:45 UTC***

### Current Slate: Game Picks & Vegas +EV Edges

| Matchup | Kickoff | Pick | Win Prob | Vegas Edge | Signal | Weather |
| --- | --- | --- | --- | --- | --- | --- |
| TEN @ DET | 2026-12-13 1:00 PM ET | DET (-531) | 81.3% | +0.4% |  Slight Edge | Dome / Indoor (70°F) |
| CHI @ MIA | 2026-12-13 1:00 PM ET | CHI (-1580) | 80.0% | -10.4% | Market Aligned | 81°F • Wind 17 mph |
| NYG @ SEA | 2026-12-13 4:25 PM ET | SEA (-469) | 74.5% | -4.7% | Market Aligned | 45°F • Wind 4 mph • Precip 40% |
| ATL @ CLE | 2026-12-13 1:00 PM ET | CLE (-188) | 67.8% | +5.1% |  +EV Value | 49°F • Wind 11 mph |
| PIT @ JAX | 2026-12-14 8:15 PM ET | JAX (-273) | 66.9% | -3.4% | Market Aligned | 67°F • Wind 6 mph • Precip 86% |
| NO @ CAR | 2026-12-13 1:00 PM ET | CAR (-280) | 66.4% | -4.4% | Market Aligned | 54°F • Wind 4 mph |
| LA @ SF | 2026-12-13 4:25 PM ET | SF (-241) | 65.0% | -3.0% | Market Aligned | 57°F • Wind 8 mph |
| LAC @ LV | 2026-12-13 4:05 PM ET | LV (-165) | 62.2% | +2.4% |  Slight Edge | Dome / Indoor (70°F) |
| BUF @ GB | 2026-12-13 8:20 PM ET | BUF (-151) | 59.2% | +1.4% |  Slight Edge | 31°F • Wind 4 mph |
| DEN @ NYJ | 2026-12-13 1:00 PM ET | DEN (-185) | 59.0% | -3.3% | Market Aligned | 56°F • Wind 10 mph |
| TB @ BAL | 2026-12-13 1:00 PM ET | BAL (-135) | 58.4% | +3.3% |  Slight Edge | 56°F • Wind 12 mph |
| MIN @ NE | 2026-12-10 8:15 PM ET | NE (195) | 54.7% | +22.1% |  +EV Value | 35°F • Wind 4 mph |
| IND @ PHI | 2026-12-13 1:00 PM ET | IND (132) | 52.5% | +11.1% |  +EV Value | 54°F • Wind 10 mph |
| KC @ CIN | 2026-12-13 1:00 PM ET | KC (-131) | 50.6% | -3.9% | Market Aligned | 48°F • Wind 5 mph • Precip 36% |
| HOU @ WAS | 2026-12-13 1:00 PM ET | HOU (-163) | 50.4% | -9.1% | Market Aligned | 56°F • Wind 11 mph |

### Top 10 Anytime Touchdown Leaders

| Player | Pos | Matchup | Anytime TD % | Fair Odds |
| --- | --- | --- | --- | --- |
| Chuba Hubbard | RB | CAR vs. NO | 78.1% | -357.0 |
| James Cook | RB | BUF vs. GB | 60.5% | -153.0 |
| Kenneth Walker III | RB | KC vs. CIN | 57.7% | -136.0 |
| Tony Pollard | RB | TEN vs. DET | 57.2% | -133.0 |
| Jonathan Taylor | RB | IND vs. PHI | 56.2% | -128.0 |
| Christian McCaffrey | RB | SF vs. LA | 55.9% | -127.0 |
| Bucky Irving | RB | TB vs. BAL | 53.4% | -115.0 |
| Zach Charbonnet | RB | SEA vs. NYG | 51.9% | -108.0 |
| Amon-Ra St. Brown | WR | DET vs. TEN | 48.0% | 108.0 |
| Jaxon Smith-Njigba | WR | SEA vs. NYG | 47.0% | 113.0 |
<!-- LIVE_PICKS_END -->

* **Interactive Web App :** **[nfl-predictor-prem.streamlit.app](https://nfl-predictor-prem.streamlit.app/)** — Browse weekly game picks, inspect full head-to-head offensive breakdowns, search any player, and view live season accuracy metrics.
* **Raw Weekly CSVs in This Repo:**
  * **Weekly Game Winners:** [`data/latest_predictions.csv`](data/latest_predictions.csv)
  * **Weekly Player Yards, Receptions & TD Odds:** [`data/latest_player_predictions.csv`](data/latest_player_predictions.csv)
  * **Season Game Accuracy Log:** [`data/season_game_tracker.csv`](data/season_game_tracker.csv)
  * **Season Player Prop Accuracy Log:** [`data/season_player_tracker.csv`](data/season_player_tracker.csv)

---

## Running It Locally (Optional)

If you want to run the dashboard, generate projections, or inspect a matchup on your own computer:

```bash
# 1. Install required packages
pip install -r requirements.txt
pip install nflreadpy scikit-learn joblib pyarrow requests

# 2. Launch the interactive web dashboard locally
streamlit run dashboard.py

# 3. Generate this week's game predictions
PYTHONPATH=src python src/build_features.py && PYTHONPATH=src python src/predict_sunday.py

# 4. Look up a specific player or an entire game matchup
python src/predict_players.py --player "Justin Jefferson"
python src/predict_players.py --team KC

# 5. Grade completed games and player props against final box scores
python src/evaluate_results.py
