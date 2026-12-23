# UK Online Retail: what turns a first-time buyer into a loyal customer?
 
An analysis of two years of orders from a UK online gift retailer, looking at which new customers come back and how much revenue sits with customers who may be drifting away.
 
**[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/harneet.matharoo1703/viz/UKOnlineRetailCustomerLoyalty/Dashboard1)**
 
![Dashboard](images/dashboard.png)
 
## Key findings
 
1. **Only 39.0% of new customers ordered again within 90 days** (3,562 new customers studied).
2. **Customers whose first order was large came back more often:** 45.7%, compared with 38.3% for regular first orders (p = 0.008).
3. **When people first bought mattered more than what they bought.** December 2010 starters came back least (16%), while August 2010 starters reached 50%. Differences between product categories could be chance (p = 0.26).
4. **An early cancellation was not a warning sign.** 50.9% of customers who cancelled something in their first 30 days ordered again in the following 90 days, compared with 35.8% of those who did not.
5. **About £0.76m, or 10% of the last 12 months' net revenue from repeat customers, came from customers who now look to be drifting away.** The range is £0.4m to £1.0m, depending on how strictly "drifting" is defined.
 
These are associations. They do not prove that one thing causes another.
 
## What the business could try
 
- **Follow up with customers who first buy in November and December**, before the quiet months after Christmas. Test it on some customers first, and compare them with a group that is not contacted.
- **Contact the highest-value drifting customers first**, as a few large customers make up much of the revenue at risk.
- **Do not treat an early cancellation as a sign that a customer is lost.**
 
## Data
 
[Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) from the UCI Machine Learning Repository (CC BY 4.0). It has 1,067,371 rows covering 1 December 2009 to 9 December 2011. Many of the retailer's customers are wholesalers.
 
The raw data is not stored in this repository because of its size.
 
## Cleaning
 
Every step was logged so that the row counts add up.
 
| Step | Rows removed | Rows left |
|---|---:|---:|
| Raw data | | 1,067,371 |
| Exact duplicates | 34,335 | 1,033,036 |
| Bad-debt adjustments | 6 | 1,033,030 |
| Non-product codes (postage, fees and similar) | 5,798 | 1,027,232 |
| Price of zero or less | 5,962 | 1,021,270 |
 
The remaining rows were split into 1,003,355 sales lines and 17,915 cancellation lines. Of the sales lines, 77.4% have a customer ID. The rest could not be used for customer analysis.
 
## Method
 
**Who counts as a new customer.** The data starts in December 2009, so many customers seen in the first few months were probably not new. I only used customers first seen from March 2010 onwards, and left out anyone who had not yet had a full 90 days to return.
 
**Large first order.** 500 items or more, which is roughly the largest 10% of first orders.
 
**Product category.** The data has no categories, so I built them from keywords in product names. 34% of first-order product lines did not match any category and were labelled "Other".
 
**Early cancellations.** I compared cancellations in days 0 to 30 with orders in days 31 to 120, so the cancellation always came first. Active customers have more chances to cancel, so I also compared customers with similar early activity:
 
| Ordered again in days 1 to 30? | Did not cancel | Cancelled | p-value |
|---|---:|---:|---:|
| No | 32.0% | 44.5% | < 0.001 |
| Yes | 59.5% | 67.7% | 0.085 (not conclusive) |
 
**Drifting customers.** Customers with at least two orders, including one in the last 12 months, who have been silent for more than twice their usual gap between orders (minimum 30 days). The result depends on this rule, so I tested others:
 
| Silent for more than | Net revenue at risk | Share of net revenue |
|---|---:|---:|
| 1.5 times usual gap | £989,379 | 12.8% |
| **2 times usual gap (used)** | **£756,176** | **9.8%** |
| 3 times usual gap | £523,453 | 6.8% |
| 4 times usual gap | £411,294 | 5.3% |
 
**A correction along the way.** My first estimate was £888,513. Checking the largest customers showed that one £77,184 total had been fully cancelled, so I switched to revenue net of cancellations.
 
## Limitations
 
- The 500-item cut-off is a judgement call, and I have not yet tested other cut-offs.
- Order size is measured before cancellations, so some large first orders may later have been cancelled.
- The differences between months are unlikely to be chance (p < 0.001), but December 2010 is based on only 76 customers, and the data covers about two years, so the pattern may not repeat every year.
- Revenue at risk is what drifting customers spent in the last 12 months. It is not a forecast of what will be lost.
- A few large customers can noticeably change the revenue at risk figure.
 
## Tools
 
- **Python (pandas, SciPy, Matplotlib):** cleaning, analysis, chi-square tests and charts
- **Excel:** stakeholder workbook with pivot tables, a chart and an XLOOKUP customer search
- **Tableau Public:** interactive dashboard
 
## Files
 
| File or folder | What it contains |
|---|---|
| `01_load_and_explore.ipynb` | Loading and exploring the raw data |
| `02_clean.ipynb` | Cleaning, with a row count at each step |
| `03_customers.ipynb` | Customer analysis, statistical tests and revenue at risk |
| `excel/customer_workbook.xlsx` | Workbook for stakeholders |
| `tableau/` | Data behind the dashboard |
| `images/` | Charts and dashboard picture |
 
To run it, download the dataset, save it as `data/online_retail_II.xlsx`, and run the notebooks in order.
 
## Next steps
 
- Cohort retention and RFM (recency, frequency, monetary value) analysis in SQL
- Test other cut-offs for a large first order
- A one-page memo for a Head of Marketing

## Use of AI

I used Claude (Anthropic) to help formulate some of the questions, explain new concepts, and draft this README. I ran every step myself, checked that the results matched across Python, Excel and Tableau, and built the workbook and dashboard.

## Author

Harneet Kaur Matharoo