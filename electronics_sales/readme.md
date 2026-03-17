# Order & Product Analytics Dashboards

This project provides interactive dashboards for analyzing order dynamics, customer demographics, product performance, and customer feedback. The dashboards are built using four main tables: **Orders**, **Products**, **Customers**, and **Reviews**.

---

## Table Overview

### 1. Orders Table
Contains transactional data for all customer orders.
- **Key Fields:** Order ID, Customer ID, Product ID, Order Date, Quantity, Shipping Cost, Order Status (Completed, Cancelled, Pending), Total Price

### 2. Products Table
Details about each product available for sale.
- **Key Fields:** Product ID, Product Name, Category, Supplier, Price, Stock, Product Rating

### 3. Customers Table
Demographic and membership information for each customer.
- **Key Fields:** Customer ID, Name, Gender, Membership Status (Bronze, Silver, Gold, Platinum), Income, Total Orders

### 4. Reviews Table
Customer feedback and sentiment analysis for products.
- **Key Fields:** Review ID, Product ID, Customer ID, Review Source (Website/App), Sentiment (Positive/Negative/Neutral), Comment, Verification Status, Review Date

---

## Dashboard Features

### Order Dynamics by Customers
- Total customers, orders, and quantity
- Shipping cost analysis
- Top 10 customers by order value
- Total and average income
- Order status breakdown (Completed, Cancelled, Pending)
- Gender distribution
- Membership status distribution

### Products Performance and Feedback
- Total and average product price
- Product categories and supplier count
- Product verification status
- Review sources and sentiment analysis
- Most frequent review comments
- Product price and count trends
- Top products per supplier

---

## Data Sources

All dashboards are powered by the following CSV files:
- `customers.csv`
- `products.csv`
- `orders.csv`
- `reviews.csv`

---

## License

This project is for educational and analytical purposes.