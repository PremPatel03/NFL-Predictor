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
*Last automatically updated: **2026-12-25 02:53 UTC***

### Current Slate: Game Picks & Vegas +EV Edges

| Matchup | Kickoff | Pick | Win Prob | Vegas Edge | Signal | Weather |
| --- | --- | --- | --- | --- | --- | --- |
| NYG @ DET | 2026-12-28 8:15 PM ET | DET (-274) | 73.8% | +3.4% |  Slight Edge | Dome / Indoor (70°F) |
| CIN @ IND | 2026-12-26 4:30 PM ET | CIN (-397) | 69.2% | -7.6% | Market Aligned | 45°F • Wind 9 mph |
| SF @ KC | 2026-12-27 4:25 PM ET | SF (-177) | 66.3% | +4.9% |  +EV Value | 48°F • Wind 5 mph |
| WAS @ MIN | 2026-12-26 8:00 PM ET | MIN (-329) | 64.9% | -8.8% | Market Aligned | Dome / Indoor (70°F) |
| LAC @ MIA | 2026-12-27 1:00 PM ET | LAC (-209) | 61.7% | -3.3% | Market Aligned | 78°F • Wind 8 mph |
| HOU @ PHI | 2026-12-24 8:15 PM ET | HOU (-287) | 60.1% | -11.2% | Market Aligned | 62°F • Wind 7 mph • Precip 93% |
| JAX @ DAL | 2026-12-27 8:20 PM ET | JAX (-204) | 59.8% | -4.7% | Market Aligned | 54°F • Wind 6 mph |
| GB @ CHI | 2026-12-25 1:00 PM ET | CHI (-173) | 59.6% | -1.2% | Market Aligned | 28°F • Wind 15 mph |
| ARI @ NO | 2026-12-27 1:00 PM ET | NO (-285) | 59.6% | -11.5% | Market Aligned | Dome / Indoor (70°F) |
| LA @ SEA | 2026-12-25 8:15 PM ET | SEA (-207) | 59.4% | -5.4% | Market Aligned | 42°F • Wind 6 mph |
| BUF @ DEN | 2026-12-25 4:30 PM ET | BUF (-177) | 57.9% | -3.5% | Market Aligned | 57°F • Wind 0 mph |
| NE @ NYJ | 2026-12-27 1:00 PM ET | NE (126) | 54.0% | +11.5% |  +EV Value | 46°F • Wind 4 mph |
| TB @ ATL | 2026-12-27 1:00 PM ET | TB (-152) | 51.2% | -6.8% | Market Aligned | 49°F • Wind 15 mph • Precip 58% |
| CLE @ BAL | 2026-12-27 1:00 PM ET | CLE (135) | 50.9% | +10.0% |  +EV Value | 45°F • Wind 11 mph |
| CAR @ PIT | 2026-12-27 1:00 PM ET | PIT (126) | 50.6% | +8.2% |  +EV Value | 40°F • Wind 4 mph |
| TEN @ LV | 2026-12-27 4:05 PM ET | LV (-154) | 50.3% | -7.9% | Market Aligned | Dome / Indoor (70°F) |

### Top 10 Anytime Touchdown Leaders

| Player | Pos | Matchup | Anytime TD % | Fair Odds |
| --- | --- | --- | --- | --- |
| Jahmyr Gibbs | RB | DET vs. NYG | 80.2% | -404.0 |
| Chuba Hubbard | RB | CAR vs. PIT | 72.1% | -259.0 |
| Tony Pollard | RB | TEN vs. LV | 63.0% | -170.0 |
| Kenneth Walker III | RB | KC vs. SF | 60.0% | -150.0 |
| James Cook | RB | BUF vs. DEN | 58.9% | -144.0 |
| Christian McCaffrey | RB | SF vs. KC | 58.3% | -140.0 |
| Bucky Irving | RB | TB vs. ATL | 56.6% | -131.0 |
| Ja'Marr Chase | WR | CIN vs. IND | 53.4% | -115.0 |
| Bhayshul Tuten | RB | JAX vs. DAL | 53.1% | -113.0 |
| Ashton Jeanty | RB | LV vs. TEN | 52.5% | -110.0 |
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
