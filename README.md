# Euro 2024 Tactical Match Report: Portugal vs Czech Republic

A Python-based tactical breakdown built with free **StatsBomb Open Data** and `mplsoccer`. This report visualizes shot quality (xG), final-third pass entries, and pre-substitution passing structure to explain how the match unfolded beyond the box score.

---

## Executive Summary
* **Scoreline vs. xG:** Portugal 2-1 Czech Republic (1.84 vs 0.31 non-own-goal xG). The result matched the chance quality of both teams. Portugal clearly deserved to win based on the quality of their chances.
* **Progression Pattern:** Portugal directed most final-third entries through the left flank, while Czech Republic relied more on direct balls on the right flank.
* **In-Possession Structure:** Before the first substitution (62'), Ferreira and Mendes formed the highest-volume passing link, while Leao operated was the most isolated.

---

## Match Visuals

### 1. Shot Map & Expected Goals (xG)
![Shot Map and xG](outputs/shot_map_xg.png)
*Bubble size scales with StatsBomb xG; gold borders indicate goals. Penalty shootouts (period 5) and own goals are excluded from xG totals so finishing metrics stay clean.*

### 2. Final-Third Pass Entries
![Final-Third Pass Entries](outputs/final_third_entries.png)
*Passes starting before `x = 80` and ending at or beyond `x = 80` (StatsBomb 120 × 80 pitch). Green = completed (`pass_outcome` is `NaN`); red = incomplete.*

### 3. Pre-Substitution Pass Network
![Pass Network](outputs/pass_network.png)
*Average open-play pass locations (nodes sized by pass volume) and combined passes between teammates (edges filtered to `>= 5` passes) prior to the team's first substitution.*

---

## Methodology & Caveats
* **Data Source:** [StatsBomb Open Data](https://github.com/statsbomb/open-data) via `statsbombpy`. No raw event JSON files are redistributed in this repository.
* **Own Goals:** Recorded separately under `Own Goal For` / `Own Goal Against` events rather than `Shot` rows, so they are omitted from shot maps and xG sums.
* **Set-Piece Filtering:** Throw-ins, corners, free kicks, kick-offs, and goal kicks are removed from the pass network to avoid distorting players' open-play average positions.
* **Sample Size:** A single match highlights game-state effects; broader tactical claims require multi-match rolling averages.

---

## How to Reproduce
```bash
pip install pandas matplotlib mplsoccer statsbombpy