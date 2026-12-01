# STAT184-HW-Template
 STAT184 Github Day 1 HW Template
## Introduction

This repository contains my STAT 184 Assignment 4.1, the Berkeley Admissions Bias Study. I used R and Quarto to examine whether the overall difference in admission rates by gender was also present within individual majors. The dataset contains 12,763 applications to UC Berkeley in 1973. Each row records the year, major, gender, and admission outcome for one application.

## Implementation

I imported `berkeley_dataset.xlsx` using `readxl` and inspected the data with `head()`, `summary()`, and `table()`. I used `dplyr` to count applications and acceptances and calculate admission rates by gender, by major, and by major and gender.

One challenge was figuring out how to interpret the overall gender gap when majors had different admission rates and attracted different numbers of applicants. I used `ggplot2` to compare application counts and admission rates by gender within each major. I also used `pivot_wider()` to place the two rates in separate columns so I could calculate the male admission rate minus the female admission rate for each major.

```r
admission_rates_gender_major <- data %>%
    group_by(Major, Gender) %>%
    summarize(
        Total = n(),
        Accepted = sum(Admission == "Accepted"),
        Admission_Rate = Accepted / Total,
        .groups = "drop"
    )
```

## Results

Overall, 44.3% of male applicants and 34.6% of female applicants were accepted, a gap of about 9.7 percentage points. Male applicants submitted more applications to Majors A and B, which had the highest overall admission rates. Female applicants submitted more applications to Majors C and E, which had lower admission rates.

![Grouped bar chart comparing male and female admission rates within each major](admission-rates-by-major-and-gender.png)

The plot shows that the direction of the gender gap varied by major. Female applicants had the largest advantage in Major A, while male applicants had higher admission rates in some other majors. The results show why it matters to consider where people applied when interpreting the overall gap. Determining whether discrimination occurred would require additional evidence.

## Contact

For questions about this project, contact Anderson White at [Penn State email](mailto:YOUR_PENN_STATE_EMAIL).
