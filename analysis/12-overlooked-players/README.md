# 12 — Overlooked Players by Ownership Range (2026/27)

Who is worth picking that few managers own? For each ownership range, shortlist the regular starters
with the best expected points over the next 4 gameweeks, then replay the season to see whether it works.
Terms are defined in [GLOSSARY.md](../../GLOSSARY.md).

- **Notebook:** [overlooked_players_26.ipynb](overlooked_players_26.ipynb) (season to date, official FPL API).
- **Ranges:** under 1%, 1-5%, 5-10%, 10-20%, 20%+. The first three count as overlooked.
- **Regular:** played 60+ minutes in at least 3 of his last 4 matches.

## Output
- **Frequent scorers:** players with at least √GW (rounded down) scores of 10+, or at least twice that many
  returns (5+), and their ownership at every deadline.
- **Shortlist:** the top 5 available players per range, with price, ownership, expected points per
  gameweek (`xPts`), season totals and upcoming fixtures.
- **Replay:** for each past gameweek from GW7, the shortlist as it would have looked then, held for 3
  gameweeks and compared with every regular in the same range.
- **Certainty check:** a 95% range for the shortlist's edge in the overlooked ranges.

All settings are in the first code cell.

## Caveats
- The scoring weights are set by hand, not fitted. The replay is small: picks repeat and holding periods
  overlap, so read the 95% range before trusting an edge.
- Past injury flags are not in the API, so the replay filters on recent minutes only. The live shortlist
  also drops anyone flagged injured, doubtful or suspended.
- The replay uses the fixture list as it stands now, so a match that was moved is placed at its new date.
- `xPts` ignores rotation risk beyond the regular filter, yellow cards and suspensions to come.
- Refreshed after each gameweek by the [GW analysis workflow](../../.github/workflows/gw-analysis.yml),
  normally before the next deadline. Re-run it by hand near the deadline for the latest injuries.
