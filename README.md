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
*Last automatically updated: **2026-12-18 01:55 UTC***

### Current Slate: Game Picks & Vegas +EV Edges

| Matchup | Kickoff | Pick | Win Prob | Vegas Edge | Signal | Weather |
| --- | --- | --- | --- | --- | --- | --- |
| SF @ LAC | 2026-12-17 8:15 PM ET | SF (-522) | 83.5% | +2.8% |  Slight Edge | Dome / Indoor (70°F) |
| MIA @ GB | 2026-12-20 1:00 PM ET | GB (-870) | 81.4% | -4.8% | Market Aligned | 38°F • Wind 12 mph |
| SEA @ PHI | 2026-12-19 5:00 PM ET | SEA (-650) | 79.1% | -4.2% | Market Aligned | 36°F • Wind 5 mph |
| DEN @ LV | 2026-12-20 4:25 PM ET | DEN (-303) | 70.6% | -1.6% | Market Aligned | Dome / Indoor (70°F) |
| ATL @ WAS | 2026-12-20 1:00 PM ET | WAS (-249) | 67.8% | -0.8% | Market Aligned | 48°F • Wind 10 mph |
| NO @ TB | 2026-12-20 1:00 PM ET | TB (-327) | 65.4% | -8.2% | Market Aligned | 62°F • Wind 7 mph |
| DAL @ LA | 2026-12-20 4:25 PM ET | LA (-208) | 63.3% | -1.6% | Market Aligned | Dome / Indoor (70°F) |
| CHI @ BUF | 2026-12-19 8:20 PM ET | BUF (-160) | 61.9% | +2.8% |  Slight Edge | 30°F • Wind 12 mph |
| JAX @ HOU | 2026-12-20 1:00 PM ET | JAX (144) | 60.8% | +21.4% |  +EV Value | 60°F • Wind 9 mph • Precip 36% |
| NE @ KC | 2026-12-21 8:15 PM ET | KC (-597) | 59.7% | -22.6% | Market Aligned | 58°F • Wind 22 mph |
| CIN @ CAR | 2026-12-20 1:00 PM ET | CIN (-189) | 59.0% | -3.8% | Market Aligned | 51°F • Wind 5 mph |
| BAL @ PIT | 2026-12-20 1:00 PM ET | PIT (-137) | 57.7% | +2.2% |  Slight Edge | 43°F • Wind 10 mph |
| DET @ MIN | 2026-12-20 8:20 PM ET | DET (172) | 54.2% | +18.9% |  +EV Value | Dome / Indoor (70°F) |
| CLE @ NYG | 2026-12-20 1:00 PM ET | CLE (128) | 52.2% | +10.1% |  +EV Value | 44°F • Wind 12 mph |
| NYJ @ ARI | 2026-12-20 4:05 PM ET | ARI (196) | 50.7% | +18.2% |  +EV Value | 71°F • Wind 5 mph |
| IND @ TEN | 2026-12-20 1:00 PM ET | TEN (-101) | 50.2% | +1.9% |  Slight Edge | 53°F • Wind 7 mph |

### Top 10 Anytime Touchdown Leaders

| Player | Pos | Matchup | Anytime TD % | Fair Odds |
| --- | --- | --- | --- | --- |
| Chuba Hubbard | RB | CAR vs. CIN | 78.1% | -357.0 |
| Jahmyr Gibbs | RB | DET vs. MIN | 70.6% | -241.0 |
| James Cook | RB | BUF vs. CHI | 64.8% | -184.0 |
| Jonathan Taylor | RB | IND vs. TEN | 63.1% | -171.0 |
| Tony Pollard | RB | TEN vs. IND | 60.6% | -154.0 |
| Christian McCaffrey | RB | SF vs. LAC | 60.4% | -152.0 |
| Bucky Irving | RB | TB vs. NO | 59.5% | -147.0 |
| Kenneth Walker III | RB | KC vs. NE | 56.7% | -131.0 |
| Blake Corum | RB | LA vs. DAL | 53.4% | -115.0 |
| Javonte Williams | RB | DAL vs. LA | 52.8% | -112.0 |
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
