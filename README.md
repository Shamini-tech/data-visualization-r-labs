# Data Visualization Lab: R and Power BI

Seven exercises in data visualization and multivariate analysis, using student, e-commerce, healthcare, road accident, retail and social media sample datasets.

**Tools:** R, ggplot2, dplyr, lubridate, GGally, hexbin, Power BI

| # | Exercise | Techniques |
|---|----------|------------|
| 1 | [Data charts](#1-data-charts) | Bar, line, pie |
| 2 | [Visualization techniques](#2-visualization-techniques) | Histogram, box plot, heatmap |
| 3 | [Multivariate patterns](#3-multivariate-patterns) | Scatter plot matrix, correlation |
| 4 | [Visual encoding](#4-visual-encoding) | Colour, size, shape |
| 5 | [Dashboard design](#5-dashboard-design) | KPI cards, slicers, bar chart |
| 6 | [Multivariate displays](#6-multivariate-displays) | Parallel coordinates, bubble, trellis |
| 7 | [Over-plotting reduction](#7-over-plotting-reduction) | Alpha blending, jitter, hexbin |

---

## 1. Data charts

Student performance across five subjects and two internal tests.

| Subject averages | Test trend |
|---|---|
| ![Subject averages](images/ex1-subject-average.png) | ![Test trend](images/ex1-test-trend.png) |

![Grade distribution](images/ex1-grade-distribution.png)

- Python had the highest average internal mark (70.2) and DAA the lowest (60.9).
- The average fell from 66.4 in Test 1 to 64.5 in Test 2.
- B was the most common grade (16 of 50 records).

## 2. Visualization techniques

100 e-commerce transactions.

| Histogram | Box plot |
|---|---|
| ![Histogram](images/ex2-histogram.png) | ![Box plot](images/ex2-boxplot.png) |

![Monthly sales heatmap](images/ex2-heatmap.png)

- The median transaction amount was about 2,849.
- April looks weak only because the data stops on 9 April.

## 3. Multivariate patterns

Relationships between age, BMI, glucose level and blood pressure.

![Scatter plot matrix](images/ex3-scatter-matrix.png)

- All overall correlations are weak (below 0.3 in size). The strongest is between glucose level and blood pressure (0.26).

## 4. Visual encoding

Accident records encoded by location, severity (colour), frequency (size) and type (shape).

![Accident severity and frequency](images/ex4-accidents.png)

- City Road had the most accidents (20 of 50).

## 5. Dashboard design

A Power BI dashboard with attendance and performance cards, semester and department slicers, and a count of grades by subject.

![Power BI dashboard](images/ex5-powerbi-dashboard.png)

## 6. Multivariate displays

Sales and profit for 50 retail orders.

![Parallel coordinates](images/ex6-parallel.png)

| Bubble chart | Trellis display |
|---|---|
| ![Bubble chart](images/ex6-bubble.png) | ![Trellis display](images/ex6-trellis.png) |

- 13 of the 50 orders made a loss.
- Sales and profit show almost no correlation, so higher sales did not mean higher profit.
- The West region had the highest total profit.

## 7. Over-plotting reduction

Likes against comments for 100 social media posts.

| Raw plot | Alpha blending |
|---|---|
| ![Raw plot](images/ex7-raw.png) | ![Alpha blending](images/ex7-alpha.png) |
| **Jittering** | **Hexbin** |
| ![Jittering](images/ex7-jitter.png) | ![Hexbin](images/ex7-hexbin.png) |

- With only 100 points there is little overlap, so this mainly demonstrates the techniques. Their benefit grows with larger datasets.

---

## How to run

1. Install the packages (run once in R):

   ```r
   install.packages(c("ggplot2", "dplyr", "lubridate", "GGally", "hexbin"))
   ```

2. Open an exercise's `.R` file in RStudio.
3. Choose **Session → Set Working Directory → To Source File Location**.
4. Run the script.

The Power BI file is in the Exercise 5 folder (`.pbix`).

## Author

**Shamini S**, B.Tech Artificial Intelligence and Data Science, Kumaraguru College of Technology
