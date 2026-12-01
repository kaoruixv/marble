# Roster references — checked 29 November 2026

- Premier League: https://www.premierleague.com/en/clubs?se=8 ; https://www.premierleague.com/en/news/4673099/the-202627-premier-league-season-officially-starts/
- Bundesliga: https://www.bundesliga.com/en/bundesliga/table
- 2. Bundesliga: https://www.bundesliga.com/en/2bundesliga/table
- UEFA Champions League: https://www.uefa.com/uefachampionsleague/clubs/ (league phase only)
- UEFA Europa League: https://www.uefa.com/uefaeuropaleague/clubs/ (league phase only)
- UEFA Conference League: https://www.uefa.com/uefaconferenceleague/clubs/ (league phase only)
- Leicester City: https://www.lcfc.com/media-article/leicester-city-lcfc-sky-bet-league-one-efl-fixtures-released
- Remaining domestic rosters, including EFL divisions, National League and 3. Liga: https://rankings.citizenofnowhere.org/football/world-leagues (secondary roster aggregation from API-Football, not independently verified against every league's official website). The EFL official tables did not expose complete rows in the retrieved pages.

The snapshot uses explicit club lists, not country-to-top-division inference. No current domestic division tag is guessed for clubs outside the covered roster lists. Some club names are shortened for legibility. The audit checks internal consistency; it cannot guarantee the external sources contain no errors.

## v0.5.4 expansion
- Serie B 2026/27 roster: https://www.ninetyminutesplus.com/league/serie-b/teams and https://www.transfermarkt.com/serie-b/startseite/wettbewerb/IT2
- Serie C 2026/27 regional groups: https://www.tuttoc.com/altre-news/serie-2026-2027-ufficializzata-composizione-gironi-442398 (29 July 2026)
- Other club rosters inherited from the previous release, not re-audited here. New ratings and placeholder kit colours are fictional. Historical identities are sandbox extras, not current FIFA members. Rules are simplified examples, not official regulations.

## v0.5.8 club rating seeds
- ClubElo, https://clubelo.com/2026-08-01 — dated club-level Elo values (1 August 2026). Manual ID crosswalk in expansion.js covers 444 of 606 clubs, and is not an exhaustive independent identity audit. Remaining 162 use explicitly labelled estimated league priors and deterministic variation. Continental tags no longer supply rating bonuses. Roster membership is unchanged; rating snapshot date is chosen to approximate the beginning of the roster season.
