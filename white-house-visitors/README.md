# Half-Smokes at the Gate: A Business Plan Built on Visitor Logs

![hero](../images/white-house-visitors.png)

**The scenario:** Dee runs a half-smoke cart outside the White House visitor entrance. Business was dead for a couple of years, but the crowds came roaring back in 2022. She wants to buy a second cart, and her brother-in-law Marcus has the money - but he runs a hardware store and wants to see the numbers, not a pile of charts.

**The question:** Is the foot traffic real, and when and where should a second cart park to cash in on it?

**What the data said:**
- **The tours came back, and so did the foot traffic.** Public tours restarted April 15, 2022, and visitor records went from 1,185 in January 2022 to 17,400 in June and 87,061 in December.
- **Not everyone walks past the cart.** About 1 in 4 records are visitors headed somewhere other than the White House itself - mostly the Eisenhower building next door, plus the Vice President's residence across town.
- **Two days a week is the whole market.** In spring, 99.96% of tour records land on a Friday or Saturday.
- **December is huge, but it's a different crowd.** Holiday tours ran on every day of the week (12 days in early December), about 29% of tour visitors arrive in groups of 200+ (buses), and 59% of event guests show up after 2 p.m. Spring tourists, meanwhile, eat lunch: 60% arrive before noon.

**Visuals:** log-scale line chart, waffle chart, step chart, stacked bar, grouped bar, and area chart.

**Tools:** Python (pandas, matplotlib) for the analysis and charts; the one-page infographic is laid out in HTML/CSS.

**Data:** [White House visitor logs](https://bidenwhitehouse.archives.gov/disclosures/visitor-logs/) (WAVES access records): all of 2021, January - June 2022, and December 2022.

**Files:**
- `white_house_visitors_analysis.ipynb` - the full analysis, with every number on the infographic stored in a facts cheat sheet at the end
- `half_smokes_infographic.pdf` - the final one-page business plan, plus the design notes
- `figures/` - the six charts as PNGs
- `*WAVES-ACCESS-RECORDS*.csv` - the eight monthly visitor-log files (the notebook picks up any CSV with `WAVES` in its name)

The notebook uses Bebas Neue and Barlow (both free on Google Fonts) if they're in a local `fonts/` folder, and falls back to DejaVu Sans if they aren't.
