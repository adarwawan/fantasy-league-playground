# Fantasy League Analysis

The language used to study how FPL points are scored and conceded.

## Language

**Return**:
A player scoring 5 or more FPL points in one match, from any source.
_Avoid_: Attacking return (goals and assists only), haul

**Double digit**:
A return of 10 or more points. Every double digit is also a return.
_Avoid_: Haul, big return

**Conceding team**:
The team whose opponents' returns are being counted.
_Avoid_: Defence, victim

**Attacking team**:
The team whose players got the returns against the conceding team, whatever their position.
_Avoid_: Opponent, scoring team

**Trend**:
How a conceding team's recent returns conceded compare with its season average: worse (more), better (fewer) or same.
_Avoid_: Form

**Returns conceded**:
The number of players on the attacking team who got a return against the conceding team, including those who played only briefly. It counts players, not points.
_Avoid_: Points conceded

**Difficulty**:
How hard it is to get returns against a team, read from its returns conceded per match this season: more conceded is easier.
_Avoid_: FDR (FPL's own pre-season rating, a different measure)

**Fixture ticker**:
Each team's upcoming opponents by gameweek, coloured by difficulty. The defensive ticker reads difficulty from returns conceded to GK and DEF; the attacking ticker from returns conceded to MID and FWD.
