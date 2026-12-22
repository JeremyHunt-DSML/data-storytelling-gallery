# Operation Carry-On: The Syndicate's TSA Field Briefing

![hero](../images/tsa-complaints-syndicate.png)

**The scenario:** A (very fictional) smuggling syndicate moves unpasteurized French cheese, oversized snow globes, and 4-ounce bottles of luxury shampoo through U.S. airports. Their Chief Data Analyst mines public TSA complaint data and delivers the findings as a "Top Secret / Burn After Reading" case file.

**The question:** Which airports should the operatives route through, which ones should they avoid, and when?

**What the data said:**
- **PreCheck is the complaint lane.** 60% of all 1.37 million complaints since 2015 are about PreCheck, driven by an easier complaint webform TSA launched in May 2021.
- **Size isn't heat.** Ranked by raw complaints in 2024 at the 65 large and medium hubs, Atlanta is #1. Ranked per 100,000 passenger boardings, it's #25 - and Albuquerque jumps from #48 to #1. The quietest hubs are Minneapolis (2.5), Kansas City (2.7), and San Francisco (2.7).
- **Hands-on hot spots:** Detroit, Boston, Newark, Tampa, and JFK log the most screening and pat-down complaints per passenger.
- **Timing matters.** Every complaint type has a slow season, and pat-down complaints spike in July (+26%) and August (+29%), so the briefing says to move the goods in January and February.
- **The caveat (the ethics section):** since 2023, about 4 in 5 complaints have no airport recorded, and complaints measure how annoyed travelers were - not how strict the officers are.

**Visuals:** line chart, stacked bar, choropleth map with airport markers, seasonal heatmap, Sankey diagram, ranked per-passenger bar, and box plot with jittered points - seven chart types in all.

**Tools:** Python - pandas, matplotlib, Plotly (Sankey), GeoPandas (choropleth). The deck itself is HTML/CSS printed to PDF with headless Chromium via Playwright; the builder script is in the notebook appendix.

**Data:**
- [TSA complaint counts](https://github.com/data-liberation-project/tsa-complaint-counts) from the Data Liberation Project (by airport, category, and subcategory, Jan 2015 - Sep 2025)
- [FAA commercial service enplanements](https://www.faa.gov/airports/planning_capacity/passenger_allcargo_stats/passenger), CY2024 and CY2025, for the per-passenger rates
- [IATA/ICAO airport codes](https://github.com/ip2location/ip2location-iata-icao) from IP2Location, to map airports to states
- [U.S. state outlines (GeoJSON)](https://github.com/PublicaMundi/MappingAPI/blob/master/data/geojson/us-states.json) from PublicaMundi

`complaints-by-subcategory.csv` is about 94 MB - too big for GitHub - so it isn't included here. Grab it from the [Data Liberation Project repo](https://github.com/data-liberation-project/tsa-complaint-counts) and drop it into `data/` before re-running the notebook. Everything else is already in `data/`.

**Files:**
- `tsa_complaints_analysis.ipynb` - the full analysis: data checks, all seven charts, the facts cheat sheet, and the deck builder
- `operation_carry_on_deck.pdf` - the final 12-slide case-file deck
- `data/` - complaint counts by airport and category, the FAA enplanements file, airport codes, and state outlines
- `figs/` - the seven charts as PNGs

The typewriter fonts (Special Elite and Courier Prime) are free on Google Fonts. Drop them into a `fonts/` folder next to the notebook for the full case-file look; without them, the charts fall back to a standard monospace font.
