# Lab 1: Exploring Canada's Labour Market with R

**Course alignment:** An Introduction to Data Science Methods (McMaster STATS 2DA3-style) · **Language:** R · **Time:** about 2 hours

Students work through a complete small data science workflow on Statistics Canada's Labour Force Survey (Table 14-10-0287-01): import the data straight into R, tidy it with `dplyr`, summarise it, visualise it with `ggplot2`, and make one-month-ahead predictions tested against a naive baseline.

- **Lab file:** [`lab-01-labour-force-data.Rmd`](lab-01-labour-force-data.Rmd)
- **Rendered version with outputs:** [view the knitted lab](https://sabakrish.github.io/Data-Science-Teaching/courses/STATS-2DA3/lab-01-labour-force-data/lab-01-labour-force-data.html)
- **Assessment:** 7 written questions and a 20-mark rubric (inside the lab)

### Learning outcomes

1. Import an official dataset into R and inspect its structure.
2. Use `filter`, `select`, `mutate`, `group_by` and `summarise` to build an analysis-ready table.
3. Build clear, labelled time-series plots with `ggplot2`.
4. Explain prediction by training on past data and testing on later data.
5. Communicate findings in a reproducible R Markdown report.

### To run it

```r
install.packages(c("tidyverse", "cansim"))
```

Then open the `.Rmd` file in RStudio and click **Knit**.
