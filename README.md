# Is Fandango Still Inflating Ratings? A Statistical Comparison in R

A descriptive-statistics project in R that checks whether Fandango's movie ratings changed after a 2015 FiveThirtyEight article accused the site of inflating its star ratings. I compare rating distributions from before and after the article to see whether anything shifted. This started as a Dataquest guided project; I worked through it to practise comparing distributions and summarising data in R.

## What it does

- Reads two samples of Fandango ratings, one collected before the FiveThirtyEight article (2015) and one after (2016), and isolates the relevant rating columns.
- Reframes the question into one the data can actually answer: comparing ratings for popular movies in 2015 versus 2016, as a practical proxy for "did the system change."
- Compares the two years using kernel density plots, relative frequency distributions, and summary statistics (mean, median, mode), visualised with `ggplot2`.

## Key result

The 2016 rating distribution sits slightly to the left of 2015, meaning ratings were a little lower after the article:

- Mean fell by about 0.2 stars (roughly a 5% drop).
- Mode fell by 0.5 stars; the median stayed the same.
- Perfect 5-star ratings dropped from about 7% of movies in 2015 to under 1% in 2016.

The change is real but modest: on average, popular movies in 2016 were rated slightly lower than in 2015. The analysis doesn't prove Fandango deliberately changed its system, only that the ratings shifted down over that period.

## How to run

Open `fandango_ratings_comparison.Rmd` in RStudio with the two CSV files in the same folder and knit it. The rendered report is in `fandango_ratings_comparison.md`.

## Tech stack

R, tidyverse (`readr`, `dplyr`, `ggplot2`). Written in R Markdown.

## Notes

- The two samples were collected with somewhat different criteria, so this is a comparison between two years of popular-movie ratings rather than a controlled before/after experiment. The conclusion describes a difference in the data, not a proven cause.
