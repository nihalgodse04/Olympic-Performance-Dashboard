# DAX Measures and Calculated Columns

All measures live in the `_measures` table. Names match the Power BI model.

## Core measures

// Total medals from the official medal tally (team medals count once)
total_medals = SUM(Olympic_Games_Medal_Tally[total])

// Countries in the country lookup (234 after removing the duplicate ROC row)
total_countries = COUNT(Olympics_Country[country])

// Distinct athletes who competed (one row per athlete in results)
total_athletes = DISTINCTCOUNT(Olympic_Athlete_Event_Results[athlete_id])

// Gold, Silver, Bronze split (Medal_Types is the tally unpivoted)
totalMedals1 = SUM(Medal_Types[medals])

// Medal efficiency: medals per 100 athletes (ADD BEFORE PUBLISHING)
Medal Efficiency = DIVIDE([total_medals], [total_athletes]) * 100

## Athlete measures

// Athletes who won at least one medal
athleteWithMedals =
CALCULATE(
    DISTINCTCOUNT(Olympic_Athlete_Event_Results[athlete_id]),
    Olympic_Athlete_Event_Results[medal] IN {"Gold", "Silver", "Bronze"}
)

// Share of athletes who won a medal
medalWinner(%) = DIVIDE([athleteWithMedals], [total_athletes])

// Medals per athlete (team medals count once per athlete, which is correct for people)
Athlete_Medals =
CALCULATE(
    COUNTROWS(Olympic_Athlete_Event_Results),
    Olympic_Athlete_Event_Results[medal] IN {"Gold", "Silver", "Bronze"}
)

// Number of different Games an athlete took part in
Olympic Appearances = DISTINCTCOUNT(Olympic_Athlete_Event_Results[edition_id])

## Sport and event measures

total_sports = DISTINCTCOUNT(Olympic_Results[sport])

// One row per event per Games in Olympic_Results
Total Events = COUNTROWS(Olympic_Results)

// Medals counted once per event and medal type, so team medals are not inflated
Medals Awarded = DISTINCTCOUNT(Olympic_Athlete_Event_Results[medal_key])

## Host measures

// Games actually held (excludes the 5 cancelled due to war)
Games Hosted =
CALCULATE(
    COUNTROWS(Olympics_Games),
    Olympics_Games[isHeld] <> "Not held due to war"
)

## Age measures (limits of 10 to 80 remove bad birth years)

avg_age =
CALCULATE(
    AVERAGE(Olympic_Athlete_Event_Results[Age_at_Games]),
    Olympic_Athlete_Event_Results[Age_at_Games] >= 10,
    Olympic_Athlete_Event_Results[Age_at_Games] <= 80
)

Youngest Medal Winner Age =
CALCULATE(
    MIN(Olympic_Athlete_Event_Results[Age_at_Games]),
    Olympic_Athlete_Event_Results[medal] IN {"Gold", "Silver", "Bronze"},
    Olympic_Athlete_Event_Results[Age_at_Games] >= 10,
    Olympic_Athlete_Event_Results[Age_at_Games] <= 80
)

Oldest Medal Winner Age =
CALCULATE(
    MAX(Olympic_Athlete_Event_Results[Age_at_Games]),
    Olympic_Athlete_Event_Results[medal] IN {"Gold", "Silver", "Bronze"},
    Olympic_Athlete_Event_Results[Age_at_Games] >= 10,
    Olympic_Athlete_Event_Results[Age_at_Games] <= 80
)

## Calculated columns

// Olympic_Athlete_Event_Results: age at the Games (blank if birth year is missing)
Age_at_Games =
VAR y = RELATED(Olympics_Games[year])
VAR b = RELATED(Olympic_Athlete_Bio[born_year])
RETURN IF(NOT ISBLANK(y) && NOT ISBLANK(b) && b > 1700, y - b, BLANK())

// Olympic_Athlete_Event_Results: age bands for the participation chart
Age Group =
SWITCH(TRUE(),
    ISBLANK([Age_at_Games]), BLANK(),
    [Age_at_Games] < 10, BLANK(),
    [Age_at_Games] > 80, BLANK(),
    [Age_at_Games] < 18, "Under 18",
    [Age_at_Games] < 25, "18-24",
    [Age_at_Games] < 30, "25-29",
    [Age_at_Games] < 35, "30-34",
    [Age_at_Games] < 40, "35-39",
    "40+"
)

// Used with Sort by column so age groups display in order
Age Group Order =
SWITCH([Age Group], "Under 18", 1, "18-24", 2, "25-29", 3, "30-34", 4, "35-39", 5, "40+", 6)

// Olympics_Games: host country name (LOOKUPVALUE avoids a second relationship to Country)
Host Country = LOOKUPVALUE(Olympics_Country[country], Olympics_Country[noc], Olympics_Games[country_noc])

// Olympic_Games_Medal_Tally: did the country win at its own Games?
Host Status =
IF(Olympic_Games_Medal_Tally[country_noc] = RELATED(Olympics_Games[country_noc]), "Host", "Non-Host")

// Olympic_Athlete_Bio: unique label, because many athletes share a name (ADD BEFORE PUBLISHING)
Athlete Label = Olympic_Athlete_Bio[name] & " (" & Olympic_Athlete_Bio[country_noc] & " #" & Olympic_Athlete_Bio[athlete_id] & ")"

## Power Query columns

// Olympic_Athlete_Event_Results: Medal Key. One key per medal in an event at a Games.
if List.Contains({"Gold", "Silver", "Bronze"}, [medal])
then Text.From([edition_id]) & "|" & [sport] & "|" & [event] & "|" & [medal]
else null

// Olympics_Games and Medal Tally: Season. Fixes editions with no season in the name
// (1906 Intercalated, 1956 Equestrian). ADD TO OLYMPICS_GAMES BEFORE PUBLISHING.
Conditional column: if [edition] contains "Winter" then "Winter" else "Summer"

## Why two kinds of medal count
- Country and sport views use `total_medals` and `Medals Awarded` so a team medal counts once.
- Athlete views use `Athlete_Medals` so each team member gets credit.