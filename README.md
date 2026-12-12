# Does Shape Affect Non-Dominant Hand Performance?

**Design of Experiments · Mini-Project 2** &nbsp; | &nbsp; Sultan Qaboos University · Spring 2026

**Project team** &nbsp; Nasser Al Badaai, Mohammed Al Mamari, Fahad Al Wahaibi and Hilal Al Manji

Four students used their non-dominant hands to place dots inside a circle, a square and a rotated square. The largest difference between shape averages was **0.75 dots**. Across students, the averages differed by as much as **8.33 dots**.

We used a **randomized complete block design (RCBD)** to compare shapes within each student. After accounting for differences among students, we found no statistically significant evidence that shape affected the mean dot count.

[View the data](data/dot-counts.csv) · [Read the R Markdown analysis](part2.Rmd) · [Run the analysis](#run-the-analysis)

## Experimental design

Shape was the treatment, each student formed one block, and the response was the number of dots placed inside the shape. Each student completed all three tasks once in a randomized order. This gave us 12 observations and four matched sets of measurements.

| Student | Circle | Square | Rotated square | Student mean |
| :--- | ---: | ---: | ---: | ---: |
| 1 | 30 | 29 | 35 | 31.33 |
| 2 | 41 | 36 | 37 | 38.00 |
| 3 | 29 | 32 | 28 | 29.67 |
| 4 | 35 | 35 | 35 | 35.00 |
| **Shape mean** | **33.75** | **33.00** | **33.75** | **33.50** |

The CSV preserves each student’s trial order from the experiment worksheet. The table groups the same observations by shape for comparison.

## Results

### Did the mean dot count vary by shape?

We fitted the additive model `dots ~ shape + student` in R and tested the shape effect at the 5% significance level.

| Source | Degrees of freedom | Sum of squares | Mean square | F | p-value |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Shape | 2 | 1.50 | 0.75 | 0.108 | 0.8997 |
| Student (block) | 3 | 125.67 | 41.89 | 6.008 | 0.0307 |
| Residual | 6 | 41.83 | 6.97 | — | — |

The student effect was statistically significant. Blocking allowed us to account for differences in baseline performance when comparing shapes.

### How did the circle compare with the squares, and did rotation matter?

We examined two planned contrasts. Each estimate is a difference in mean dot counts, with an individual 95% confidence interval.

| Comparison | Estimate | 95% confidence interval |
| :--- | ---: | :--- |
| Circle minus the average of both squares | +0.375 | −3.58 to 4.33 |
| Square minus rotated square | −0.750 | −5.32 to 3.82 |

Both intervals include zero. We also compared all three pairs of shapes using Bonferroni intervals with 95% family-wise coverage. None of those comparisons showed a statistically significant difference.

## What the experiment can tell us

The observed shape means were close, but four students provide limited precision. For example, the data are compatible with the square averaging about five fewer dots or four more dots than the rotated square. The experiment cannot establish that the shapes are equivalent.

Each student completed each shape only once, so the analysis cannot separate a student-by-shape interaction from random error. The recorded trial order helps us look for practice or fatigue patterns within each student.

## Run the analysis

Download the repository and keep the `data` folder beside `part2.Rmd`. The analysis uses base R for the statistics, with R Markdown and knitr for the report.

1. Open the project folder in RStudio.
2. Install the reporting packages once in the R console.

   ```r
   install.packages(c("rmarkdown", "knitr"))
   ```

3. Open `part2.Rmd` and choose **Knit → Knit to HTML**, or run the following from the repository root.

   ```r
   rmarkdown::render("part2.Rmd")
   ```

4. Open `part2.html` to review the ANOVA, diagnostics, contrasts and adjusted pairwise intervals.
