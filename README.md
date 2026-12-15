# Olist-delivery-delay-analysis
I analyzed the dataset of olist ecommerce orders from 2016 to 2018 to find the count/percentage of delayed orders how they affected the reviews and who was exactly responsible for these delay.

![Dashboard](dashboard.png)


## Question
Where are delivery delays concentrated, how much revenue do they touch, and what should operations team do?

## Tools
SQL (SQLite), Excel, Power BI

## Key findings
- 6.8% of delivered orders arrived late
- R$ 986K of item revenue was in late orders
- AL, MA and SE had the highest delay rates(Which are north eastern states)
- In 72% of late orders, the seller met the handover deadline
- Late orders averaged 2.27 review stars vs 4.29 for on-time orders

## Recommendations
- Review delivery partners and promised dates on the worst routes(particularly in north eastern region)
- Follow up with sellers who miss handover deadlines
- Plan extra capacity before large sales

## Data
Olist Brazilian E-Commerce dataset: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Files
- `sql/olist_queries.sql`: all SQL queries with results
- `insight_memo.pdf`: one-page memo
- `dashboard.png`: dashboard screenshot
