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
*Last automatically updated: **2026-12-04 00:35 UTC***

### Current Slate: Game Picks & Vegas +EV Edges

| Matchup | Kickoff | Pick | Win Prob | Vegas Edge | Signal | Weather |
| --- | --- | --- | --- | --- | --- | --- |
| MIA @ DEN | 2026-12-06 4:05 PM ET | DEN (-1380) | 78.6% | -11.0% | Market Aligned | 39°F • Wind 11 mph • Precip 46% |
| DET @ ATL | 2026-12-06 1:00 PM ET | DET (-247) | 74.0% | +5.6% |  +EV Value | 73°F • Wind 11 mph • Precip 42% |
| SF @ NYG | 2026-12-06 1:00 PM ET | SF (-315) | 73.7% | +0.8% |  Slight Edge | 50°F • Wind 10 mph |
| CIN @ CLE | 2026-12-06 1:00 PM ET | CIN (-354) | 73.0% | -2.0% | Market Aligned | 57°F • Wind 16 mph |
| LAC @ TB | 2026-12-06 1:00 PM ET | TB (-292) | 66.9% | -4.7% | Market Aligned | 85°F • Wind 10 mph |
| KC @ LA | 2026-12-03 8:15 PM ET | LA (-108) | 63.2% | +13.4% |  +EV Value | Dome / Indoor (70°F) |
| CAR @ MIN | 2026-12-06 4:25 PM ET | MIN (-316) | 62.7% | -10.3% | Market Aligned | Dome / Indoor (70°F) |
| GB @ NO | 2026-12-06 1:00 PM ET | GB (-278) | 62.5% | -8.2% | Market Aligned | Dome / Indoor (70°F) |
| BUF @ NE | 2026-12-06 4:25 PM ET | BUF (-478) | 60.8% | -18.7% | Market Aligned | 40°F • Wind 6 mph |
| WAS @ TEN | 2026-12-06 1:00 PM ET | WAS (-212) | 59.6% | -5.7% | Market Aligned | 70°F • Wind 15 mph • Precip 97% |
| DAL @ SEA | 2026-12-07 8:15 PM ET | SEA (-289) | 58.9% | -12.5% | Market Aligned | 46°F • Wind 4 mph |
| PHI @ ARI | 2026-12-06 4:05 PM ET | PHI (-216) | 54.1% | -11.6% | Market Aligned | 62°F • Wind 4 mph |
| JAX @ CHI | 2026-12-06 1:00 PM ET | CHI (-164) | 52.2% | -7.5% | Market Aligned | 48°F • Wind 13 mph • Precip 92% |
| HOU @ PIT | 2026-12-06 8:20 PM ET | PIT (114) | 50.7% | +5.7% |  +EV Value | 61°F • Wind 13 mph • Precip 97% |

### Top 10 Anytime Touchdown Leaders

| Player | Pos | Matchup | Anytime TD % | Fair Odds |
| --- | --- | --- | --- | --- |
| Jahmyr Gibbs | RB | DET vs. ATL | 84.7% | -554.0 |
| Chuba Hubbard | RB | CAR vs. MIN | 71.5% | -250.0 |
| James Cook | RB | BUF vs. NE | 69.1% | -224.0 |
| Bijan Robinson | RB | ATL vs. DET | 63.4% | -173.0 |
| Bucky Irving | RB | TB vs. LAC | 63.0% | -170.0 |
| Javonte Williams | RB | DAL vs. SEA | 61.4% | -159.0 |
| Jonah Coleman | RB | DEN vs. MIA | 57.9% | -137.0 |
| Blake Corum | RB | LA vs. KC | 56.6% | -131.0 |
| Christian McCaffrey | RB | SF vs. NYG | 55.1% | -123.0 |
| Jaxon Smith-Njigba | WR | SEA vs. DAL | 52.9% | -112.0 |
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
