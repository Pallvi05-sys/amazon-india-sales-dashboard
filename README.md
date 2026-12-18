# Amazon India Sales Dashboard
**Student:** pallvi Thakur | **Tool used:** Power BI

## 1. Project overview
This dashboard is made for Manoj to submit to his manager Ravi, who is from a non-technical background. It shows overall sales, profit, orders, category performance, order status, payment, fulfilment and state-wise performance in one place, so Ravi can quickly understand the business without technical knowledge.

## 2. Dataset
Dataset: Amazon_Sales_Data_India.xlsx from data/ folder. It has 10,000 orders with details like Order Date, Category, Product, Sales, Profit, Units Sold, Order Status, Payment Method, Fulfilment and State.

## 3. Data preparation
- Checks done: Checked missing values, duplicates and data types in Power Query.
- Fields I created: Month-Year from Order Date for monthly trend.
- How I treated cancelled and returned orders: I did not delete them. Delivered orders are counted as successful sales. Cancelled (500 orders) and Returned (485 orders) are shown separately in Order Status page to show revenue loss.

## 4. KPI definitions
- Total Sales = SUM(Sales) = 155.79M
- Total Profit = SUM(Profit) = 33.17M
- Total Orders = COUNT(Order ID) = 10K
- Total Units Sold = SUM(Units Sold) = 25K
- Average Order Value = Total Sales / Total Orders = 15.58K
- Profit Margin % = Total Profit / Total Sales * 100 = 21.29%
- Return Rate % = Returned Orders / Total Orders * 100 = 4.85%
- Cancellation Rate % = Cancelled Orders / Total Orders * 100 = 5.00%

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. Total Sales reached Rs. 155.79M across 10K orders, with Total Profit of Rs. 33.17M and Profit Margin of 21.29%.
2. Electronics & Mobiles is the top category with Rs. 124M Sales (about 80% of total sales) and Rs. 26M Profit. Next is Home & Kitchen with only Rs. 18M Sales.
3. Top product is Laptop Backpack with Rs. 27M Sales, followed by Power Bank 20000mAh with Rs. 26M and 5G Smartphone with Rs. 24M.
4. 8,147 orders were delivered, 868 shipped, 485 returned and 500 cancelled. Return Rate is 4.85% and Cancellation Rate is 5.00%.
5. UPI is the top payment method with Rs. 79M Sales and Rs. 16.7M Profit. Amazon (FBA) is the top fulfilment method with Rs. 108M Sales.
6. Maharashtra is the top state with Rs. 30M Sales and 1,840 orders, followed by Karnataka with Rs. 24M Sales and Delhi with Rs. 22M Sales. July was the highest sales month with Rs. 17.7M Sales.

## 7. Recommendations
1. Focus more stock and promotion on Electronics & Mobiles and Top products like Laptop Backpack and Power Bank, as they drive most sales.
2. Reduce returns and cancellations by improving product description, packaging and delivery time, as 985 orders (9.85%) were lost to return + cancellation.
3. Promote UPI and Amazon FBA more, as they give highest sales and profit, and promote prepaid payment to reduce COD cancellations.

## 8. How to use the dashboard
Use slicers on top - Month-Year, Category and State. Selecting any slicer will change all KPI cards and charts on that page.

## 9. Limitations
This dashboard shows only the data given in the file. It does not include marketing cost, delivery cost or customer feedback.
