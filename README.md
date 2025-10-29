# Customer Insights Predictive Model Dashboard
Customer Insights Predictive Model Dashboard using Alteryx and Power BI

## Report Findings
### Methodology: 
After completing the Alteryx demo, I made the following alterations to the process flow.
-	Rather than filling in missing values using the average spend by mosaic group, I used the average spend by mosaic sub-group. This seemed more intuitive and did result in slightly better model performance.
-	The initial model created in the demo did not utilize all available variables. I decided to create two additional models that made of the additional mosaic group features.
-	I combined the predictions for all three models (on both current and new customers) and used the data to create a Power BI report.

## Report observations:
### Page 1 – Customer Insights
-	The data consists primarily of adults in living units with fewer inhabitants.
-	Some respondents indicated that 0 adults inhabit their living unit. This cannot be correct and such cases need to either be removed or corrected.
-	The ‘O – Singles and Starters’ mosaic group has the largest total amount spent, followed by the ‘A – Power Elite’ mosaic group, and lastly the ‘G – Young, City Solos’ group.
-	The ‘O’ and ‘G’ groups are also the most populous ones, explaining their high total spending. However, the ‘A’ group is only ranked 5th in terms of number of customers.
-	The average household income for the ‘A’ group is the highest followed by the ‘B – Flourishing Families’ group.

### Page 2 – Model Predictions
-	Generally, the total amount spent increases with the number of adults inhabiting a unit, across all three models.
-	The amount spent increases with length of residence, up until roughly 20 years, at which point the average amount spent decreases over time.
-	As household income increases, total amount spent tends to increase as well.
-	The predicted spend pattern by mosaic group generally follows the observed total spend by mosaic group observed on the previous page.
-	The average difference between the actual amount spent and the predicted amount spent for current customers varies significantly by model. Models 1 and 2 generally tend to underestimate the spending of groups ‘O’ and onwards. This is because these groups were not explicitly included in those models as features. Model 3 does a better job of estimating total spend for these groups on average, however overestimates for groups ‘M – Families in Motion’ and ‘N – Pastoral Pride’. This is most likely due to the very small sample sizes for these groups (32 and 7 records respectively).

### Page 3 – Model Comparison
-	The model demonstrated in the demo (Model 1), explains roughly 54% of the variance in the data.
-	Model 1 only included mosaic groups A – D as explicit features. With Model 2, we additionally create an “Other” group for any customers not within those mosaic groups. This roughly increases the percentage of variance explained by 1%.
-	When we instead include every mosaic group as its own feature (A – S), we see that the final percentage of variance explained is roughly 56%. The improvements in model performance are not very large, however are worth noting.
-	In terms of feature importance, household income plays the most significant role in determining total spend, regardless of model. The relative importance of this feature is also very large.
-	Other variables such as length of residence, number of adult inhabitants and whether a customer has children were also found to be significant though not nearly as much as household income.
-	With regards to the mosaic groups, ‘A’ was always identified as the most important group for estimating total spend. 
-	For Model 2, the “Other” group that was added was found to be third most important in terms of features.
-	For Model 3, the “O” mosaic group was found to be next most important after “A”. This is most likely because “O” was the most populous mosaic group.

