# Digital vs. Physical: Does a Book's Publication Year Change How We Read It?

**INFO 3312 Data Communication · Cornell University · Spring 2026 · Mini-project**
**Author:** Jasmine Pearson

🔗 **[View the project →](https://jasminecpearson.github.io/info3312-sp26-mini-proj/)**

![Final visualization: checkouts by publication year, digital vs. physical](images/final-plot.png)
<!-- Save a screenshot of the final chart as images/final-plot.png, or update this path -->

## Overview

Using Seattle Public Library checkout records for a list of the 500 "greatest" novels, this
project asks whether **a book's publication year affects whether people borrow it digitally
or physically**.

## Key findings

- **2020 books went digital.** Titles published in 2020 were checked out digitally more often
  than physically, which lines up with COVID-19, when library buildings were largely closed.
  Physical reading rebounded for books published after the pandemic.
- **Digital keeps growing.** Ebook and audiobook checkouts have risen while print checkouts
  have declined.
- **Seasonality.** Checkouts peak in January, July, and August and dip from April to June.

## Data

- **Source:** Seattle Public Library checkout data for the Top 500 "Greatest" Novels
  (`top_500_spl_df.csv.gz`), with 350,893 rows and 46 variables, including usage class (digital/physical),
  checkouts, material type, publication year, Goodreads ratings, and author details.
- **Cleaning:** Extracted four-digit publication years with regex. Because the data has no
  digital copies of pre-2000 books, I limited the analysis to books published in 2000 or later
  (292,769 rows).

## Process

1. Explored checkout patterns by month, material type, and usage class.
2. Sketched three design options and combined the strongest elements of the first two.
3. Built the final chart: a smoothed line plot of checkouts by publication year with direct
   labels instead of a legend, a dashed reference line at 2020, and a minimal custom theme.

## Tools

R · tidyverse (dplyr, tidyr, ggplot2, stringr, lubridate) · skimr · ggtext · Quarto

## Limitations & next steps

- No digital records exist for books published before 2000, which narrowed the scope.
- Next, I'd add checkout year, author gender, and genre, and test whether certain genres gained
  readers during the pandemic.

## Acknowledgments

Completed for INFO 3312 at Cornell University. Generative AI was used to help write the regex
for extracting publication years and to draft alt text, as disclosed in the project.

## Run it yourself

```r
# Open the project in RStudio, then:
quarto::quarto_render()
```
