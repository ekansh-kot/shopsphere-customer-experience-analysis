# What drives customer satisfaction at ShopSphere?

Of the 1,500 customers in this retail case, 1,018 gave ShopSphere a perfect 10. Among those customers, 151 gave at least one part of the experience just one or two stars. The overall score tells only part of the story. Which part of the shopping experience should the retailer improve first?

Team Walking Debt built this Excel analysis for Round 2 of Tathya 4.0. It follows the case data from the original customer records to a comparison of four possible priorities.

[Open the Excel workbook](./shopsphere-customer-experience.xlsx)

## What customers reported

| Finding | Result | Workbook reference |
| --- | ---: | --- |
| Customer records after removing 12 duplicates | 1,500 of 1,512 | `Data Cleaning Log` |
| Customers who gave an overall score of 8/10 or below | 194 of 1,500 (12.93%) | `Intro Page!D13`, `Control Panel!B6` |
| Lowest average experience rating | Value for money, 3.63/5 | `Summary Stats!D14` |
| Highest average experience rating | Product quality, 3.89/5 | `Summary Stats!D13` |

## Delivery has the largest modelled effect

The workbook compares an ordinary regression with a censored regression that accounts for the concentration of scores at 10. Its scenarios raise one experience rating at a time by a quarter star, with a ceiling of five stars. For delivery, the predicted share scoring 8 or below falls from **13.51% to 11.21%**. For value for money, it falls to **11.60%**. These estimates describe what the fitted model predicts for the case sample. A customer pilot would test whether an intervention delivers that change.

![Predicted reduction in the share scoring 8 or below after a quarter-star increase. Delivery leads at 2.30 percentage points, followed by quality at 2.10, value for money at 1.91 and digital experience at 1.28.](./assets/rating-scenarios.png)

The case also asks which idea the retailer can deliver. On the five equally weighted criteria in `Challenge Scoring`, **Better Products and Value** ranks first at **4.4/5**, ahead of delivery at 4.0/5. Value scores 5/5 for fit with the case constraints, including a ₹5 lakh launch ceiling and a 30-day deadline. Delivery scores 3/5 on that criterion. The concept, cost estimate, operating-cost check and launch plan are still open in this version.

## Try a scenario in Excel

1. Open `Simulation` in desktop Excel. Column D in the results table shows the predicted share scoring 8 or below. Column E shows the change from the modelled baseline in percentage points.
2. In a working copy, enter `0.25` in `Simulation!F29` to raise value for money in the first custom scenario. Its result in `Simulation!D51` should match the built-in value scenario in `Simulation!D40` at about **11.60%**. Clear the input to restore the starting case.
3. To see how those numbers are estimated, follow `Clean Data`, `Regression Model` and `Sim Engine`. The original case records are in `Raw Data`. The `Data Cleaning Log` explains how the model handles missing ratings.

Maintained by **Ekansh Kotriwala**, IIM Shillong.
