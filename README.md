#  **Simba Supermarket – SQL JOINs & Window Functions Project**

**Course:** Database Development with PL/SQL (INSY 8311\)  
 **Student Name:** Ishimwe Yves Julio     —  **ID:** 28213  
 **Instructor:** Eric Maniraguha  
 **Institution:** Adventist University of Central Africa (AUCA)  
 **Assignment:** Individual Assignment I – SQL JOINs & Window Functions

---

##  **Business Context**

**Company:** Simba Supermarket  
 **Industry:** Retail & Supermarket  
 **Department:** Sales & Marketing Analytics

Simba Supermarket is a growing retail business that wants to build a website and internal analytics system to better understand its customers, their purchasing interests, and product performance. By analyzing past sales data, the supermarket aims to improve marketing strategies and make better decisions about which products to buy in bulk.

---

##  **Data Challenge**

Simba Supermarket currently stores customer, product, and sales information but lacks meaningful analysis. The challenge is to combine data from multiple tables and use analytical SQL functions to understand customer behavior, sales trends, and product demand.

---

##  **Expected Outcome**

The analysis should help management:

* Identify top-selling products

* Understand customer spending behavior

* Track sales growth over time

* Segment customers for targeted marketing

* Support better bulk purchasing decisions

---

##  **Success Criteria**

The project meets the following five measurable goals:

1. Identify top customers or products using **ranking functions**

2. Calculate running monthly sales totals using **SUM() OVER()**

3. Measure month-to-month sales changes using **LAG()**

4. Segment customers into spending groups using **NTILE(4)**

5. Analyze trends using a **three-month moving average**

---

##  **Database Schema Design**

The database consists of **three related tables**:

* `customers` – stores customer details

* `products` – stores product information

* `sales` – stores transaction records

### **Entity Relationship Diagram (ERD)**

`erDiagram`  
    `CUSTOMERS {`  
        `int customer_id PK`  
        `varchar full_name`  
        `varchar region`  
    `}`

    `PRODUCTS {`  
        `int product_id PK`  
        `varchar product_name`  
        `varchar category`  
        `numeric unit_price`  
    `}`

    `SALES {`  
        `int sale_id PK`  
        `date sale_date`  
        `int quantity`  
        `int customer_id FK`  
        `int product_id FK`  
    `}`

    `CUSTOMERS ||--o{ SALES : makes`  
    `PRODUCTS ||--o{ SALES : contains`

---

##  **Part A – SQL JOINs Implementation**

### **1️. INNER JOIN – Valid Sales Records**

**Purpose:** Retrieve sales that have valid customers and products.

`SELECT c.full_name, c.region, p.product_name, s.quantity, s.sale_date`  
`FROM sales s`  
`INNER JOIN customers c ON s.customer_id = c.customer_id`  
`INNER JOIN products p ON s.product_id = p.product_id;`

**Interpretation:**  
 This query shows only valid transactions where both the customer and product exist. It helps Simba Supermarket analyze real sales activity.

---

### **2️. LEFT JOIN – Customers with No Sales**

**Purpose:** Identify customers who have never made a purchase.

`SELECT c.full_name, c.region`  
`FROM customers c`  
`LEFT JOIN sales s ON c.customer_id = s.customer_id`  
`WHERE s.sale_id IS NULL;`

**Interpretation:**  
 This helps the supermarket identify inactive customers who can be targeted with promotions.

---

### **3️. RIGHT JOIN – Products with No Sales**

**Purpose:** Detect products that have never been sold.

`SELECT p.product_name`  
`FROM sales s`  
`RIGHT JOIN products p ON s.product_id = p.product_id`  
`WHERE s.sale_id IS NULL;`

**Interpretation:**  
 Products with no sales may need better marketing or should be reconsidered for future stocking.

---

### **4️. FULL OUTER JOIN – Complete Data Comparison**

**Purpose:** Show customers and products even when no sales exist.

`SELECT c.full_name, p.product_name, s.sale_id`  
`FROM customers c`  
`FULL OUTER JOIN sales s ON c.customer_id = s.customer_id`  
`FULL OUTER JOIN products p ON s.product_id = p.product_id;`

**Interpretation:**  
 This provides a full overview of all customers, products, and sales, including unmatched records.

---

### **5️. SELF JOIN – Customers in the Same Region**

**Purpose:** Compare customers from the same region.

`SELECT c1.full_name AS customer_one, c2.full_name AS customer_two, c1.region`  
`FROM customers c1`  
`JOIN customers c2`  
`ON c1.region = c2.region`  
`AND c1.customer_id <> c2.customer_id;`

**Interpretation:**  
 This helps identify customers located in the same area for localized marketing strategies.

---

##  **Part B – SQL Window Functions**

### **1️. Running Monthly Sales Totals**

`SELECT`  
    `DATE_TRUNC('month', s.sale_date) AS sale_month,`  
    `SUM(s.quantity * p.unit_price) AS monthly_sales,`  
    `SUM(SUM(s.quantity * p.unit_price)) OVER (`  
        `ORDER BY DATE_TRUNC('month', s.sale_date)`  
    `) AS running_total`  
`FROM sales s`  
`JOIN products p ON s.product_id = p.product_id`  
`GROUP BY sale_month`  
`ORDER BY sale_month;`

**Interpretation:**  
 This shows how sales accumulate over time, helping management track growth.

---

### **2️. Month-Over-Month Sales Change (LAG)**

`SELECT`  
    `sale_month,`  
    `monthly_sales,`  
    `monthly_sales - LAG(monthly_sales) OVER (ORDER BY sale_month) AS sales_change`  
`FROM (`  
    `SELECT DATE_TRUNC('month', s.sale_date) AS sale_month,`  
           `SUM(s.quantity * p.unit_price) AS monthly_sales`  
    `FROM sales s`  
    `JOIN products p ON s.product_id = p.product_id`  
    `GROUP BY sale_month`  
`) sub;`

**Interpretation:**  
 This highlights whether sales increased or decreased compared to the previous month.

---

### **3️. Customer Segmentation (NTILE)**

`SELECT`  
    `c.full_name,`  
    `SUM(s.quantity * p.unit_price) AS total_spent,`  
    `NTILE(4) OVER (ORDER BY SUM(s.quantity * p.unit_price) DESC) AS spending_group`  
`FROM customers c`  
`JOIN sales s ON c.customer_id = s.customer_id`  
`JOIN products p ON s.product_id = p.product_id`  
`GROUP BY c.full_name;`

**Interpretation:**  
 Customers are grouped into four spending levels, which helps with targeted marketing.

---

### **4️. Three-Month Moving Average**

`SELECT`  
    `sale_month,`  
    `monthly_sales,`  
    `AVG(monthly_sales) OVER (`  
        `ORDER BY sale_month`  
        `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW`  
    `) AS three_month_moving_avg`  
`FROM (`  
    `SELECT DATE_TRUNC('month', s.sale_date) AS sale_month,`  
           `SUM(s.quantity * p.unit_price) AS monthly_sales`  
    `FROM sales s`  
    `JOIN products p ON s.product_id = p.product_id`  
    `GROUP BY sale_month`  
`) sub`  
`ORDER BY sale_month;`

**Interpretation:**  
 This smooths sales fluctuations and helps identify long-term trends.

---

##  **Results Analysis**

### **Descriptive (What happened?)**

Sales increased gradually over the months, with food products contributing the most revenue.

### **Diagnostic (Why did it happen?)**

High-demand household and food items were purchased repeatedly, and customers from certain regions were more active.

### **Prescriptive (What should be done?)**

Simba Supermarket should stock fast-moving products in bulk and design promotions for low-spending customers.

---

##  **References**

* PostgreSQL Official Documentation

* W3Schools SQL Tutorials

* Course lecture notes (INSY 8311\)

---

##  **Academic Integrity Statement**

“All sources were properly cited. Implementations and analysis represent original work. No AI-generated content was copied without attribution or adaptation.”

