# Grandpa Sal, We Need to Talk

![hero](../images/ny-lottery-grandpa-sal.png)

**The scenario:** Every day since New York launched Pick 10 in 1987, Grandpa Sal has played the same ten numbers - his grandkids' birthdays - plus a Powerball and Mega Millions ticket whenever the jackpot gets juicy. The grandkids are staging an intervention between the turkey and the pie, with a Power BI deck on the living room TV.

**The question:** Should Sal retire his "system" and put the daily dollar somewhere it actually grows?

**What the data said:**
- **The system was a dud from the start.** Replaying all 13,570 of Sal's tickets against every real Pick 10 draw: $13,570 spent, $4,810 won, **net -$8,760** - about 35 cents back on every dollar. His best night ever matched 7 numbers and paid $40.
- **Birthdays are a trap.** About 39% of Pick 10's board is 31 or under, and on an average night only about 8 of the 20 numbers drawn land there - exactly what chance predicts.
- **No number is lucky or "due."** Every number in all three games comes up at the rate pure chance predicts (chi-square p-values of 0.40 to 0.94), and the gaps between appearances follow the theoretical curve across 271,320 real gaps.
- **Bigger jackpots, worse odds.** The lotteries kept expanding their number pools: Mega Millions went from 1 in 135 million to 1 in 303 million, and Powerball from 1 in 195 million to 1 in 292 million.

**Visuals:** column chart, histogram, actual-vs-theoretical density curve, small-multiple bar charts, scatter plot, bubble chart, and a big-number finale card.

**Tools:** Power BI for the deck; Python (pandas, NumPy, SciPy) to replay Sal's tickets, run the checks, and shape the tidy CSVs Power BI reads.

**Data:** New York State Lottery winning numbers from [data.ny.gov](https://data.ny.gov/): [Pick 10 (1987 on)](https://data.ny.gov/Government-Finance/Lottery-Pick-10-Winning-Numbers-Beginning-1987/bycu-cw7c), [Mega Millions (2002 on)](https://data.ny.gov/Government-Finance/Lottery-Mega-Millions-Winning-Numbers-Beginning-20/5xaw-6ayf), and [Powerball (2010 on)](https://data.ny.gov/Government-Finance/Lottery-Powerball-Winning-Numbers-Beginning-2010/d6yy-54nr), pulled April 21, 2024.

**Files:**
- `lottery_data_prep.ipynb` - the Python prep: replays Sal's tickets, runs the fairness checks, and writes the CSVs in `powerbi/`
- `grandpa_sal_deck.pdf` - the finished deck as a PDF
- `screenshots/` - PNGs of every Power BI report page
- `powerbi/` - the tidy CSVs the report reads, plus the custom `grandpa_sal_theme.json`
- `Lottery_*.csv` - the raw winning-number files from data.ny.gov
