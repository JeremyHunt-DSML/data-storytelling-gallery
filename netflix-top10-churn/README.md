# Netflix Top 10: One Week and Out

![hero](../images/netflix-top10-churn.png)

**The scenario:** Sterling Vane broke out with one huge hit and has been coasting on it ever since. Netflix wants Sterling to lead a big English-language thriller called "Pigeonageddon." Sterling's agent thinks that's a trap, and writes a memo (with pictures, since Sterling doesn't read numbers) making the case for a Korean co-production instead.

**The question:** Take the splashy global project, or sign with a market that actually remembers its hits?

**What the data said:**
- **The global Top 10 is a conveyor belt, not a throne room.** Of 1,924 titles, 34% are gone after a single week, nearly two-thirds are gone within two, and only about 4% are still charting at week eight.
- **Churn is everywhere.** Every one of 93 markets burns through one-week wonders at roughly the same rate (23.7% to 42.4%), with no link to how closely a market follows the global list (p = 0.27).
- **Independent taste means longer runs.** Markets that march to their own beat keep titles around far longer (r = -0.65, p = 1.8 x 10^-12). South Korea holds 8.6% of its titles for 8+ weeks; the U.S. holds 2.6%.
- **The ceiling isn't in English.** The most-watched series on Netflix's most-popular list, *Squid Game* (265 million views in its first 91 days), is Korean.

**Visuals:** distribution bar chart, survival curve, diverging bar chart, scatter plots with trendlines, and a ranked horizontal bar chart.

**Tools:** Python - pandas, matplotlib, and SciPy.

**Data:** [Netflix Top 10](https://top10.netflix.com/) weekly global and per-country lists (July 2021 - April 2024) and the most-popular list.

**Files:**
- `netflix_top10_analysis.ipynb` - the full analysis, with every number in the memo stored in a facts cheat sheet at the end
- `sterling_vane_memo.pdf` - the final memo to the client, plus the project notes
- `figures/` - the six charts as PNGs
- `all-weeks-global-netflix.xlsx`, `all-weeks-countries-netflix.xlsx`, `most-popular-netflix.xlsx` - the source data

The notebook uses Lora and Poppins (both free on Google Fonts) to match the memo if they're in a local `fonts/` folder, and falls back to DejaVu Serif and DejaVu Sans if they aren't.
