# Xu Manyou — Data Science Portfolio

University of Macau · CISC7204 Class D. I am developing skills in data analysis, predictive modelling and data visualization through practical coursework.

## Technical skills
- Python, pandas, NumPy, CSV processing and validation
- Linear regression, Ridge, polynomial features and R² evaluation
- Matplotlib, Seaborn, Jupyter notebooks and reproducible documentation

## Semester Project — US Tariff Exposure and Import Value by Product Sector in 2026

**Status:** Completed descriptive analysis for January–August 2026. Team project with He Zhuoyan.

**Research question:** Which US HS chapters combine large imports for consumption with high calculated duties per dollar of imports?

**Research Significance.** Understanding which product categories face high tariff burdens can help businesses and researchers identify sectors with greater exposure to import costs. Comparing import values and calculated duties also helps explain how tariff exposure varies across industries.

**Approach:** Validate the USA Trade Online monthly and YTD totals, select 96 HS chapters, calculate duty burdens and identify duty concentration.

![Calculated duty rankings](top_duties.png)

**Findings:** USD 173.497 billion in calculated duties on USD 2.274 trillion of imports, or a 7.63% calculated burden. Vehicles lead at USD 28.02 billion; the top ten chapters account for 72.03% of included duties.

![Scale and intensity](scale_and_burden.png)

HS 73 and 76 have calculated burdens of 40.17% and 40.14%. Calculated duties may differ from cash collected. The chapter-level eight-month snapshot cannot establish causation.

**Limitation Example.** Suppose vehicle imports fell during the study period. Changes in consumer demand, exchange rates, or supply chain conditions could also explain the decline. This analysis cannot isolate the effect of tariffs from those factors.

[Project repository](https://github.com/XuManyou/data-science-project)

## Assignment 01 — King County house price modelling
**Status:** Completed. Polynomial Ridge achieved test R² 0.700274 versus 0.647876 for Ridge on the course split. A single split and pre-split imputation limit inference.

![Held-out model comparison](ridge_test.png)

[Assignment 01 repository](https://github.com/XuManyou/CISC7204-Assignment-01)

## Assignment 02 — Automobile sales during recessions
**Status:** Completed coursework showcase. In the educational reference dataset, recession observations average 648.5 sales versus 2,816.8 in non-recession observations. The comparison is descriptive.

![Mean sales by recession status](recession_sales.png)

[Assignment 02 repository](https://github.com/XuManyou/CISC7204-Assignment-02)


