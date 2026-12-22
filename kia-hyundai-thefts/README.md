# Lock It or Lose It: Big Earl Wants to Help You Keep Your Kia in the Driveway

![hero](../images/kia-hyundai-thefts.png)

**The scenario:** Big Earl has been hawking steering wheel locks out of a Milwaukee strip mall since the '90s. Then the "Kia Boyz" trend hit, and his Gripinators started flying off the shelf. Now he's going national with a loud, flashy, late-night-infomercial flyer.

**The question:** Should Kia and Hyundai owners trust the free software fix, or lock the wheel with cold, hard steel?

**What the data said:**
- **Milwaukee was ground zero.** Kias and Hyundais went from 5.9% of stolen cars in 2019 to 66.5% in 2021 (peaking at 71.4% in April 2021), about a year before the rest of the country caught on.
- **Then it went coast to coast.** By December 2022, Kias and Hyundais were 44% of everything stolen across 13 major cities, and nearly 4 in 5 police agencies nationwide saw car thefts climb between 2019 and 2022.
- **Earl's next markets are down I-94.** Milwaukee had the biggest jump in Kia/Hyundai share from 2020 to 2022 (+37.8 points), with Minneapolis and Chicago right behind.
- **The fix isn't fixing it (according to Earl).** The Kia/Hyundai share of thefts hit its high of 33.6% in May 2023, three months *after* the free software update. In fairness to the fix, the share had been climbing fast and mostly leveled off once the update came out, and the data can't tell us which cars got it. So we can't say for sure whether it worked.

**Visuals:** stacked area, stacked bar, ranked bar, pie, treemap, and an area chart with the software-fix date marked.

**Tools:** R and R Markdown - readr, readxl, dplyr, tidyr, ggplot2, scales, and treemapify.

**Data:** [Motherboard (VICE News) Kia/Hyundai theft data](https://docs.google.com/spreadsheets/d/1-6614t_Ata5k7oESrm-HAdF1uOe8aPGRaQECl44GYeE), covering monthly thefts for Milwaukee, 13 major cities, a 65-city panel, and a national police-agency map file. Context from [USAFacts](https://usafacts.org/data-projects/car-thefts).

**Files:**
- `kia_hyundai_thefts.Rmd` - the full analysis in R Markdown
- `kia_hyundai_thefts.html` - the knitted version, with code, output, and charts in one page
- `big_earl_flyer.pdf` - the final infomercial flyer
- `figures/` - the six charts as PNGs
- `KiaHyundaiMilwaukeeData.csv`, `kiaHyundaiThefts.csv`, `carTheftsMap.csv`, `Motherboard VICE News Kia Hyundai Theft Data.xlsx` - the source data
