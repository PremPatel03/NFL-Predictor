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
*Last automatically updated: **2026-12-11 11:55 UTC***

### Current Slate: Game Picks & Vegas +EV Edges

| Matchup | Kickoff | Pick | Win Prob | Vegas Edge | Signal | Weather |
| --- | --- | --- | --- | --- | --- | --- |
| TEN @ DET | 2026-12-13 1:00 PM ET | DET (-575) | 82.3% | +0.4% |  Slight Edge | Dome / Indoor (70°F) |
| CHI @ MIA | 2026-12-13 1:00 PM ET | CHI (-1260) | 79.2% | -9.9% | Market Aligned | 80°F • Wind 21 mph |
| NYG @ SEA | 2026-12-13 4:25 PM ET | SEA (-419) | 72.5% | -5.1% | Market Aligned | 44°F • Wind 5 mph • Precip 80% |
| LAC @ LV | 2026-12-13 4:05 PM ET | LV (-172) | 67.5% | +6.7% |  +EV Value | Dome / Indoor (70°F) |
| PIT @ JAX | 2026-12-14 8:15 PM ET | JAX (-306) | 66.9% | -5.6% | Market Aligned | 66°F • Wind 13 mph • Precip 54% |
| NO @ CAR | 2026-12-13 1:00 PM ET | CAR (-255) | 63.7% | -5.3% | Market Aligned | 56°F • Wind 4 mph |
| ATL @ CLE | 2026-12-13 1:00 PM ET | CLE (-173) | 62.4% | +1.5% |  Slight Edge | 46°F • Wind 11 mph • Precip 47% |
| BUF @ GB | 2026-12-13 8:20 PM ET | BUF (-144) | 62.4% | +5.7% |  +EV Value | 30°F • Wind 7 mph |
| LA @ SF | 2026-12-13 4:25 PM ET | SF (-267) | 61.2% | -8.7% | Market Aligned | 56°F • Wind 3 mph |
| TB @ BAL | 2026-12-13 1:00 PM ET | BAL (-139) | 60.2% | +4.4% |  +EV Value | 55°F • Wind 10 mph |
| DEN @ NYJ | 2026-12-13 1:00 PM ET | DEN (-156) | 59.4% | +0.9% |  Slight Edge | 53°F • Wind 10 mph |
| HOU @ WAS | 2026-12-13 1:00 PM ET | HOU (-158) | 56.2% | -2.6% | Market Aligned | 55°F • Wind 10 mph |
| IND @ PHI | 2026-12-13 1:00 PM ET | PHI (-157) | 55.4% | -3.2% | Market Aligned | 54°F • Wind 10 mph |
| MIN @ NE | 2026-12-10 8:15 PM ET | NE (195) | 54.7% | +22.1% |  +EV Value | 35°F • Wind 4 mph |
| KC @ CIN | 2026-12-13 1:00 PM ET | KC (-147) | 51.1% | -6.0% | Market Aligned | 47°F • Wind 6 mph • Precip 84% |

### Top 10 Anytime Touchdown Leaders

| Player | Pos | Matchup | Anytime TD % | Fair Odds |
| --- | --- | --- | --- | --- |
| Jahmyr Gibbs | RB | DET vs. TEN | 81.5% | -441.0 |
| Chuba Hubbard | RB | CAR vs. NO | 68.2% | -214.0 |
| Bucky Irving | RB | TB vs. BAL | 62.5% | -167.0 |
| Kenneth Walker III | RB | KC vs. CIN | 61.3% | -158.0 |
| James Cook | RB | BUF vs. GB | 60.8% | -155.0 |
| Christian McCaffrey | RB | SF vs. LA | 59.7% | -148.0 |
| Tony Pollard | RB | TEN vs. DET | 58.1% | -139.0 |
| Zach Charbonnet | RB | SEA vs. NYG | 51.0% | -104.0 |
| Blake Corum | RB | LA vs. SF | 50.9% | -104.0 |
| Bijan Robinson | RB | ATL vs. CLE | 50.2% | -101.0 |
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
