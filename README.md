# Food-related BNPL use and late payments

## Preparing the 2025 SHED sample

Do people who use Buy Now, Pay Later (BNPL) for groceries or food delivery report late payments more often than other BNPL users? I also want to know whether the relationship changes across income groups.

I started with the Federal Reserve’s 2025 Survey of Household Economics and Decisionmaking (SHED). I checked respondent IDs, recoded the survey responses, and plotted the age distribution.

| Sample check | Result |
| --- | ---: |
| Survey respondents | 12,934 |
| Duplicate respondent IDs | 0 |
| Respondents who did not use BNPL | 10,930 |
| BNPL users in the analysis | **2,004** |
| Median age of BNPL users | 43 years |

The survey skipped the follow-up questions for non-users. Coding those blanks as “No” would have counted people who never used BNPL as people who paid on time.

I used `BNPL3` for a late payment in the past year and `BNPL6_b` for groceries or food delivery. Of the 2,004 users, **487** reported a late payment and **375** selected food. Respondents could select more than one purchase type.

**Next step** — Compare late-payment rates for the two purchase groups, first overall and then within each income bracket.

## Run this stage

The [R Markdown notebook](BNPL_Analysis.Rmd) covers sections 1–3. Keep the [survey CSV](SHED2025_BNPL_data.csv) beside the notebook. Open the notebook in RStudio. Select **Knit** for Word or **Knit to HTML** for a browser view.

Run this once in the R console if you need the packages.

```r
install.packages(c("rmarkdown", "knitr", "ggplot2"))
```

**Data source** · Federal Reserve Board, 2025 Survey of Household Economics and Decisionmaking (SHED)

<https://doi.org/10.17016/datasets.002>
