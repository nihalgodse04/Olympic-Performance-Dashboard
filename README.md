# Olympic Performance Dashboard

A 6-page Power BI dashboard that analyses Olympic history (1896 to 2022) to show where medals come from, which countries convert athletes into medals most efficiently, and how hosting, sport mix and gender balance shape results.

![Dashboard overview](dashboard_ss/page-1.png)

## Why this project
Sports bodies and national committees decide where to invest athletes, funding and hosting effort. This dashboard turns six raw Olympic datasets into answers to five practical questions:

1. How concentrated are medals among a few countries?
2. Which countries are most efficient (medals per 100 athletes)?
3. Does hosting create a measurable advantage?
4. Which sports supply the most medals and take the most athletes?
5. How has gender balance changed over time?

Note: this is a portfolio project built from a case brief, not a client engagement.

## Key findings
- 20,654 medals were awarded across 234 countries and 59 Games held.
- The top 10 countries won 51.3% of all medals; the top 3 won 25.7%.
- Host nations won a median of about 2x their usual medal haul in hosting years (55 hosting cases, higher in 65% of them).
- Medals per 100 athletes: Soviet Union 39.9, East Germany 37.4, United States 25.5, India 3.3.
- Athletics and Swimming account for roughly a quarter of all medals awarded.
- Female athlete share rose from 1.8% in 1900 to 12.5% in 1960, 38.3% in 2000 and 47.8% in 2020.

## Suggested actions (analytical hypotheses)
- Low-efficiency nations can prioritise sports with a high medal yield per athlete.
- Host nations can plan investment around the hosting cycle, since the uplift is consistent.
- Participation is near gender parity, so the next focus is event and medal parity.

## Dashboard pages
| Page | What it answers |
|---|---|
| 1. Global Medal Overview | Total medals, countries, top 10 countries, medal trend, events per Games |
| 2. Country Insights | Per-country athletes, medals, medal efficiency, medal split, yearly trend, best sports |
| 3. Athlete Spotlight | Top athletes by medals, most Games appearances, medal winners vs all athletes, age and gender of winners |
| 4. Sport and Event Analysis | Sports and events, top sports by medals, athlete participation, country dominance, sport trends |
| 5. Host Country Analysis | Games hosted per country, host vs non-host medals, host medal trend, events at host Games |
| 6. Gender and Demographics | Male vs female athletes over time, medal split, youngest and oldest winners, average age, age groups |

Navigation buttons on every page link all six pages.

## Tools and skills
Power BI Desktop, Power Query (data cleaning), DAX (measures and calculated columns), data modelling (Games and Country as shared dimensions).

## Data model
Six source tables feed the model: Athlete Bio, Athlete Event Results, Games Medal Tally, Olympic Results, Olympics Country and Olympics Games. Olympics Games and Olympics Country act as the shared dimensions. See docs/data_model.png.

## Method notes
- Team medals count once per event for country and sport views, and once per athlete for athlete views.
- Age is Games year minus birth year, so it can be off by one year.
- Early Games list sub-events separately, so event counts follow the source data.
- Games cancelled due to war are excluded from hosting counts. Historical entities such as the Soviet Union are shown separately, as in the source data.
- All data issues found and how I fixed them: docs/data_quality_log.md
- All measures and calculated columns: docs/dax_measures.md

## Limitations
- Findings are descriptive, not causal. Host uplift shows association, not proof.
- Medal efficiency compares medals to athletes entered, so it favours small, focused teams.
- Six athletes in the results are missing from the bio table and are left out of name-based charts.

## How to open
1. Download olympic_analysis.pbix.
2. Open it in Power BI Desktop (free).
3. Use the page navigation buttons to move between pages.

## Data source
Provided in the "dataset" folder. Used for educational and portfolio purposes.

## Author
Nihal Santosh Godse 
[www.linkedin.com/in/nihal-insights] | [nihalgodse04@gmail.com]
