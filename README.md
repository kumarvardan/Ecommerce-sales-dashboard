# E-commerce Sales Performance Dashboard (Power BI)

## Business problem
Which categories, states and months hit or miss their sales targets, and where does the business earn or lose profit?

## Data
Three tables: Order Details (Order ID, Amount, Profit, Quantity, Category), List of Orders (Order ID, Order Date, State, City) and Sales Target (Month, Category, Target). Period: Jan 2018 - Mar 2019 (12 months of 2018, 3 months of 2019).

## Tools
Power BI Desktop, Power Query, DAX, Power BI Service.

## Data model
Calendar and Category dimension tables connected to Order Details, List of Orders and Sales Target with one-to-many relationships.
<img width="775" height="438" alt="Screenshot 2026-12-26 184746" src="https://github.com/user-attachments/assets/d58c44a4-dbfc-4172-a203-774fa10970d4" />


## Key measures
Total Sales, Total Profit, Profit Margin %, Total Orders, Avg Order Value, Total Target, Target Achievement %, Target Variance.

## Dashboard pages
1. Overview: KPIs, monthly sales vs target, category performance
2. Geography: sales and profit by state and city, map
3. Target vs Actual: achievement by category and month

## Key insights
1. Sales reached 99.0% of target (₹432K), but only 5 of 15 months met it.
2. Electronics beat target (128.1%), Furniture was close (95.7%), Clothing missed (79.9%).
3. Clothing has the best margin (8.0%) and about 46% of profit.
4. Furniture lost ₹4.7K in 2018 and earned ₹7K in 2019; overall it is about 29% of sales but about 8% of profit.
5. Madhya Pradesh (₹1.05 lakh) and Maharashtra (₹95K) bring about 46% of sales; Maharashtra has the highest profit (₹6,176).
6. Tamil Nadu is loss-making (-₹2,216 on ₹6,087 sales).
7. 2019 covers only 3 months, so year comparisons should be read carefully.

## Recommendations
- Review Furniture costs and pricing.
- Check whether Clothing's target is realistic.
- Investigate Tamil Nadu's loss-making orders.
- Learn from Maharashtra's higher margin.
- Protect Electronics' margin as it grows.

## Limitations
No cost or discount columns, so causes are hypotheses, not confirmed facts. 2019 has only 3 months.

## Screenshots
<img width="1293" height="728" alt="overview" src="https://github.com/user-attachments/assets/ab22afee-147d-40a1-9362-e08e91f55b49" />
<img width="1297" height="712" alt="geography" src="https://github.com/user-attachments/assets/bbdec7bf-6015-4225-a241-4f863b5fa41a" />
<img width="1295" height="730" alt="target_vs_actual" src="https://github.com/user-attachments/assets/d7940b5c-3745-4eb4-a48b-3d3c40fb965c" />

## Author
Kumar Vardan | www.linkedin.com/in/Mkumarvardan05
