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
*Last automatically updated: **2026-11-29 22:53 UTC***

### Current Slate: Game Picks & Vegas +EV Edges

| Matchup | Kickoff | Pick | Win Prob | Vegas Edge | Signal | Weather |
| --- | --- | --- | --- | --- | --- | --- |
| TEN @ JAX | 2026-11-29 1:00 PM ET | JAX (-1040) | 83.6% | -3.9% | Market Aligned | 66°F • Wind 4 mph |
| NO @ CIN | 2026-11-29 1:00 PM ET | CIN (-490) | 79.3% | -0.6% | Market Aligned | 46°F • Wind 9 mph • Precip 100% |
| PHI @ DAL | 2026-11-26 4:30 PM ET | DAL (-451) | 72.9% | -5.8% | Market Aligned | Dome / Indoor (70°F) |
| GB @ LA | 2026-11-25 8:00 PM ET | LA (-137) | 72.8% | +17.3% |  +EV Value | Dome / Indoor (70°F) |
| ATL @ MIN | 2026-11-29 1:00 PM ET | MIN (-316) | 65.3% | -7.7% | Market Aligned | Dome / Indoor (70°F) |
| BAL @ HOU | 2026-11-29 1:00 PM ET | HOU (-302) | 64.2% | -8.0% | Market Aligned | Dome / Indoor (70°F) |
| SEA @ SF | 2026-11-29 4:25 PM ET | SF (-102) | 63.6% | +15.0% |  +EV Value | 67°F • Wind 10 mph |
| KC @ BUF | 2026-11-26 8:20 PM ET | BUF (-156) | 60.2% | +1.7% |  Slight Edge | 34°F • Wind 14 mph • Precip 100% |
| CHI @ DET | 2026-11-26 1:00 PM ET | DET (-101) | 59.1% | +10.8% |  +EV Value | Dome / Indoor (70°F) |
| LV @ CLE | 2026-11-29 8:20 PM ET | CLE (-261) | 59.1% | -10.4% | Market Aligned | 47°F • Wind 13 mph • Precip 87% |
| WAS @ ARI | 2026-11-29 4:25 PM ET | WAS (-310) | 58.9% | -13.8% | Market Aligned | 74°F • Wind 3 mph |
| NE @ LAC | 2026-11-29 4:05 PM ET | NE (-178) | 58.1% | -3.4% | Market Aligned | Dome / Indoor (70°F) |
| NYJ @ MIA | 2026-11-29 1:00 PM ET | NYJ (-304) | 55.7% | -16.5% | Market Aligned | 78°F • Wind 9 mph |
| CAR @ TB | 2026-11-30 8:15 PM ET | TB (-170) | 54.8% | -5.7% | Market Aligned | 63°F • Wind 5 mph |
| NYG @ IND | 2026-11-29 1:00 PM ET | NYG (-232) | 54.6% | -12.5% | Market Aligned | Dome / Indoor (70°F) |
| DEN @ PIT | 2026-11-27 3:00 PM ET | DEN (-239) | 54.3% | -13.5% | Market Aligned | 38°F • Wind 13 mph • Precip 52% |

### Top 10 Anytime Touchdown Leaders

| Player | Pos | Matchup | Anytime TD % | Fair Odds |
| --- | --- | --- | --- | --- |
| Jahmyr Gibbs | RB | DET vs. CHI | 83.3% | -501.0 |
| Javonte Williams | RB | DAL vs. PHI | 70.0% | -233.0 |
| James Cook | RB | BUF vs. KC | 68.0% | -213.0 |
| Chuba Hubbard | RB | CAR vs. TB | 62.7% | -168.0 |
| Bucky Irving | RB | TB vs. CAR | 61.7% | -161.0 |
| Blake Corum | RB | LA vs. GB | 58.8% | -143.0 |
| Bijan Robinson | RB | ATL vs. MIN | 54.9% | -122.0 |
| D'Andre Swift | RB | CHI vs. DET | 53.9% | -117.0 |
| CeeDee Lamb | WR | DAL vs. PHI | 53.5% | -115.0 |
| Puka Nacua | WR | LA vs. GB | 53.0% | -113.0 |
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
