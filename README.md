# Data Storytelling Gallery

A chart that nobody acts on is just decoration. Every project in here starts with a person who has a decision to make - a smuggler picking airports, a grandkid staging a lottery intervention, a steering-wheel-lock salesman smelling opportunity - and builds the visuals backward from that decision. Five stories, four tools, and not a single bar chart that's just there to fill space.

---

## 🎭 How to Read This

Every project is framed around a fictional client or character with a real decision to make. The characters are made up; the data, the findings, and the charts are all real.

## 🖼️ The Gallery

### ✈️ Operation Carry-On: The Syndicate's TSA Field Briefing

<a href="tsa-complaints-syndicate/"><img src="images/tsa-complaints-syndicate.png" alt="Operation Carry-On cover slide" width="720"></a>

**The scenario:** A (comedic) smuggling syndicate mines 1.37 million public TSA complaints to pick the lowest-scrutiny airports for moving cheese, snow globes, and luxury shampoo - delivered as a "Top Secret / Burn After Reading" case file.

**Tools:** Python (pandas, matplotlib, Plotly, GeoPandas)

**The headline:** Raw complaint counts just tell you which airports are big. Dividing by FAA passenger boardings flips the leaderboard: Atlanta drops from #1 to #25, little Albuquerque jumps from #48 to #1, and Minneapolis, Kansas City, and San Francisco come out as the quietest hubs in the country (about 2.5 to 2.7 complaints per 100,000 boardings).

**Visuals:** 7 chart types - line, stacked bar, choropleth map, heatmap, Sankey, ranked bar, and box plot

---

### 🎟️ Grandpa Sal, We Need to Talk

<a href="ny-lottery-grandpa-sal/"><img src="images/ny-lottery-grandpa-sal.png" alt="Mega Millions highest white ball scatter, showing the number pool expanding three times" width="720"></a>

**The scenario:** A Thanksgiving intervention for Grandpa Sal, who has played his grandkids' birthdays in the New York Pick 10 every day since 1987 and is convinced his numbers are "due."

**Tools:** Power BI (data prep in Python)

**The headline:** Replaying all 13,570 of Sal's tickets against every real draw: $13,570 spent, $4,810 won, **net -$8,760**. No number is lucky or due - every game passes a chi-square test for pure chance - and the big jackpots only got harder as the lotteries expanded their number pools (Mega Millions went from 1 in 135 million to 1 in 303 million).

**Visuals:** column chart, histogram, density curve vs. theoretical chance, small-multiple bars, scatter, bubble chart, and a big-number finale

---

### 🚗 Lock It or Lose It: Big Earl's Kia/Hyundai Theft Flyer

<a href="kia-hyundai-thefts/"><img src="images/kia-hyundai-thefts.png" alt="Lock It or Lose It flyer header" width="520"></a>

**The scenario:** "Big Earl," a Milwaukee steering-wheel-lock salesman, builds a late-night-infomercial flyer to take his Gripinator national.

**Tools:** R / R Markdown (dplyr, tidyr, ggplot2, treemapify)

**The headline:** Milwaukee was ground zero - Kias and Hyundais went from 5.9% of stolen cars in 2019 to 66.5% in 2021, about a year before the rest of the country caught on. And the free software fix in February 2023 didn't bring it back down: the Kia/Hyundai share of thefts actually hit its high (33.6%) three months *after* the update. (The data can't tell us which cars got the fix, so Earl's verdict is a little ahead of the evidence.)

**Visuals:** stacked area, stacked bar, ranked bar, pie, treemap, and an area chart with an event marker

---

### 📺 Netflix Top 10: One Week and Out

<a href="netflix-top10-churn/"><img src="images/netflix-top10-churn.png" alt="Scatter plot of market overlap with the global Top 10 vs share of titles holding eight-plus weeks" width="720"></a>

**The scenario:** A talent agent writes a memo steering a fading diva (Sterling Vane) away from a splashy English-language Netflix project ("Pigeonageddon") and toward a Korean co-production.

**Tools:** Python (pandas, matplotlib, SciPy)

**The headline:** The global Top 10 is a conveyor belt - a third of titles vanish after one week, and only about 4% survive to week eight. That churn happens everywhere, but markets with their own distinct taste (Japan, South Korea) keep titles charting far longer (r = -0.65 across 93 markets).

**Visuals:** distribution bar chart, survival curve, scatter with trendlines, diverging bar, and ranked horizontal bar

---

### 🌭 Half-Smokes at the Gate

<a href="white-house-visitors/"><img src="images/white-house-visitors.png" alt="Half-Smokes at the Gate infographic header" width="520"></a>

**The scenario:** Dee, a half-smoke cart vendor outside the White House, pitches her brother-in-law Marcus on bankrolling a second cart - using the White House visitor logs as her business plan.

**Tools:** Python (pandas, matplotlib) + an HTML/CSS infographic

**The headline:** Public tours reopened April 15, 2022, and visitor records went from a trickle to a stampede. The crowds follow a schedule Dee can work with: spring tours run Fridays and Saturdays only, 60% of tour visitors arrive before noon, and December brings bus-sized holiday groups and evening party guests.

**Visuals:** log-scale line, waffle chart, step chart, stacked bar, grouped bar, and area chart

---

## 🛠️ Tools at a Glance

| Project | Tool(s) | Standout chart types |
| --- | --- | --- |
| [TSA Complaints](tsa-complaints-syndicate/) | Python (pandas, matplotlib, Plotly, GeoPandas) | Choropleth map, Sankey, seasonal heatmap |
| [NY Lottery](ny-lottery-grandpa-sal/) | Power BI + Python prep | Bubble chart, "moving goalposts" scatter, small multiples |
| [Kia/Hyundai Thefts](kia-hyundai-thefts/) | R / R Markdown (ggplot2) | Treemap, stacked area, event-marked area |
| [Netflix Top 10](netflix-top10-churn/) | Python (pandas, matplotlib, SciPy) | Survival curve, annotated scatter, diverging bar |
| [White House Visitors](white-house-visitors/) | Python + HTML/CSS | Waffle chart, step chart, arrival-time area |

## 🔗 Related

Looking for the machine learning work? It lives in [applied-ml-notebooks](https://github.com/JeremyHunt-DSML/applied-ml-notebooks).

---

*Built end-to-end, from raw data to final story.*
