# Data Quality Log

Issues found while building the dashboard, what they would have caused, and how I fixed them.

| # | Issue | How I found it | Impact if ignored | Fix |
|---|---|---|---|---|
| 1 | Medals derived from finishing position (1st, 2nd, 3rd) | Michael Phelps showed 27 medals instead of 28; medal winners showed 33,579 instead of 31,585 | Wrong athlete rankings and medal counts. Heats, ties and shared podiums distort positions | Used the official medal column (Gold, Silver, Bronze) |
| 2 | Team medals repeated once per player | India showed 216 hockey medal rows against 12 actual medals | Country and sport medals inflated several times over | Built a Medal Key (Games, sport, event, medal) and counted it distinct for country and sport views |
| 3 | Duplicate country code ROC in the country table | Relationship could not use the code as a unique key | Broken country filters, blank slicer entry | Removed the short "ROC" row and kept "Russian Olympic Committee" |
| 4 | Different athletes share the same name (about 3,100 repeats) | Appearances chart showed names with 9 Games that no single person had | Merged people, wrong top 10 lists | Added Athlete Label (name, country code, athlete ID) |
| 5 | Some Games have no season in the name (1906 Intercalated, 1956 Equestrian) | Season extraction left blanks | Missing legend entries, wrong Summer/Winter trends | Rule-based Season column: contains "Winter" means Winter, otherwise Summer |
| 6 | Missing or invalid birth years | Age chart ran from -2000 to 2000 | Nonsense ages, wrong youngest and oldest winners | Age is blank when birth year is missing; ages limited to 10 to 80 |
| 7 | Medal Tally holds only countries that won medals (154 of 234) | Total Countries card gave 154 | "Countries participated" understated | Counted countries from the country table instead |
| 8 | Five Games not held due to war (for example 1916, 1940, 1944) | Hosting and events charts showed empty or zero Games | Overstated Games hosted, empty bars | Excluded from hosting counts with the isHeld flag |
| 9 | Six athletes in results are missing from the bio table | Athlete totals: 155,867 (results) against 155,861 (bio); a Blank name appeared in charts | Blank bars in name-based charts | Counted athletes from the results table; excluded Blank in name charts |
| 10 | Athletes who represented more than one country (about 2,000) | Checked country against athlete ID | Country athlete counts would differ by source | Counted athletes by the country they represented in the results table |
| 11 | Early Games list sub-events (for example 404 result rows for 1904) | 1904 showed more events than any modern Games | Inflated event counts for early years | Kept source values and added a footnote on the page |
| 12 | Tally total and Medal Key total differ (20,654 against 19,726) | Compared both methods | Confusing mismatch if unexplained | Documented: ties and shared podium places collapse into one key |
| 13 | Season slicer used the Tally table and could not filter athlete and event visuals | Slicer changed nothing on the gender and sport pages | Slicer looked broken | Added Season to Olympics_Games and pointed slicers to it |

## Lessons
- Check totals against a second source before trusting a measure.
- Decide what a "medal" means before counting: per athlete, per country or per event.
- Names are not keys. Use IDs.
- Cleaning decisions belong in documentation, so results can be trusted and reproduced.