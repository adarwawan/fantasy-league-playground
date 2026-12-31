# 11 — Returns Conceded per Team (2026/27)

Which teams give points away? For every match, count the opposing players who got a return.
Terms are defined in [GLOSSARY.md](../../GLOSSARY.md).

- **Notebook:** [returns_conceded_26.ipynb](returns_conceded_26.ipynb) (season to date, official FPL API).
- **Return:** 5+ FPL points in one match, from any source. **Double digit:** 10+, also a return.
- **Who counts:** every player who got on the pitch, cameos included.

## Output
- **Season table:** one row per conceding team, ranked by returns conceded per match, with double
  digits, players with a goal or assist, a GK/DEF/MID/FWD split and a home/away split. Coloured by difficulty.
- **Fixture tickers:** each team's next 6 gameweeks, sorted by the sum over all fixtures
  (doubles add, blanks count zero): a defensive ticker coloured by
  what each opponent concedes to GK + DEF, and an attacking one for MID + FWD. Both use the opponent's
  home or away average for that fixture, blended with its overall average (`VENUE_K`).
  Each row ends with up to 3 of that team's frequent scorers in the same half, as `name returns (double digits)`:
  players with at least X double digits or 2X returns, where X is √(completed gameweeks) rounded down.
- **Trend table:** season average against each team's last 6 matches, labelled worse (conceding more),
  better, or same (within 0.5 returns per match).
- **Versus grid:** conceding team × attacking team, each meeting as `returns (double digits)`.
- **Match log:** one row per match and conceding team; `conceded_by("Coventry City")` drills down.

## Caveats
- Difficulty comes from this season's returns conceded, not FPL's FDR; it ignores the
  strength of who they have played.
- The tickers' home/away averages rest on few matches per venue. The blend dampens that noise but does
  not remove it.
- The count treats a 5-point clean-sheet defender and a 20-point hat-trick alike; read it with the
  double-digit column.
- A 0-0 or clean-sheet win lifts the winner's whole back line past 5, so one shutout can add several
  returns at once. `G/A` and the position split show how much of a total is defensive.
- Averages are not adjusted for the strength of the opponents faced.
- Matches not yet marked finished are provisional: bonus points can still change.
- Refreshed after each gameweek by the [GW analysis workflow](../../.github/workflows/gw-analysis.yml).
