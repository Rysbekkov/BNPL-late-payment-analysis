# Food-related BNPL use and late payments

## Comparing late payments by purchase type and income

Among the 2,004 Buy Now, Pay Later (BNPL) users, **44.8%** of those who selected groceries or food delivery reported a late payment, compared with **19.6%** of those who did not. That is a gap of **25.2 percentage points**.

I calculated a separate rate for each income and purchase group. Each fraction shows how many users reported a late payment out of all users in that group.

| Annual household income | Food-related BNPL | Other BNPL |
| --- | ---: | ---: |
| Under \$25,000 | 57/117 (48.7%) | 104/304 (34.2%) |
| \$25,000–\$49,999 | 56/117 (47.9%) | 78/316 (24.7%) |
| \$50,000–\$99,999 | 42/93 (45.2%) | 89/475 (18.7%) |
| \$100,000 or more | 13/48 (27.1%) | 48/534 (9.0%) |
| **All incomes** | **168/375 (44.8%)** | **319/1,629 (19.6%)** |

The gap appeared in every bracket. Applying survey weights gave a similar overall comparison of **45.8% vs. 20.7%**. I also compared age, employment, education, and affordability. Among users who said BNPL was the only way to afford their last purchase, 34.6% reported a late payment, compared with 10.1% of the remaining users.

**Next step** — Use logistic regression to see how the food-related association changes after accounting for income and other differences between users.

## Run this stage

Sections 4–8 are new in this [R Markdown notebook](BNPL_Analysis.Rmd). The earlier sections are included. Keep the [survey CSV](SHED2025_BNPL_data.csv) beside the notebook. Open the notebook in RStudio. Select **Knit** for Word or **Knit to HTML** for a browser view.

Run this once in the R console if you need the packages.

```r
install.packages(c("rmarkdown", "knitr", "ggplot2"))
```

**Data source** · Federal Reserve Board, 2025 Survey of Household Economics and Decisionmaking (SHED)

<https://doi.org/10.17016/datasets.002>
