# Café Sales Data Analysis Project

## 1. Project Overview

इस प्रोजेक्ट का उद्देश्य Café के Sales Data का विश्लेषण करना है। Python और Pandas
की मदद से डेटा को load, inspect और clean किया गया है। इसके बाद revenue,
orders, popular items, category-wise sales, city-wise sales, monthly
sales, payment methods और customer ratings का analysis किया गया है। अंत में
चार visualizations और business findings/suggestions तैयार किए गए हैं।

## 2. Dataset Information

-   **Input file:** `cafe_sales.xlsx`
-   **Worksheet:** `cafe_sales`
-   **Original size:** 520 rows × 9 columns
-   **Date range:** 1 January 2026 to 30 November 2026
-   **After removing exact duplicate rows:** 500 rows
-   **Columns:** `order_id`, `order_date`, `item_name`, `category`,
    `quantity`, `unit_price`, `city`, `payment_mode`, `rating`

  Column           Description
  ---------------- --------------------------
  `order_id`       Order number
  `order_date`     Date of the order
  `item_name`      Name of the item sold
  `category`       Item category
  `quantity`       Number of units sold
  `unit_price`     Price of one unit (Rs.)
  `city`           City of the café outlet
  `payment_mode`   Method of payment
  `rating`         Customer rating (1 to 5)

## 3. Tools and Libraries

-   Python 3
-   Pandas
-   NumPy
-   Matplotlib
-   Jupyter Notebook / Google Colab / VS Code

``` python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
```

## 4. Load and Understand the Data

The uploaded source is an Excel workbook, so `read_excel()` is used. The
cleaned result is exported as a CSV file.

``` python
df = pd.read_excel("cafe_sales.xlsx", sheet_name="cafe_sales")

print(df.head())
print(df.tail())
print("Shape:", df.shape)
df.info()
print(df.describe())
```

### What these commands do

-   `head()` displays the first five rows.
-   `tail()` displays the last five rows.
-   `shape` returns the number of rows and columns.
-   `info()` displays column data types and non-null counts.
-   `describe()` provides summary statistics for numeric columns.

## 5. Data Cleaning

### 5.1 Remove duplicate rows

The original dataset contains 20 exact duplicate rows.

``` python
df = df.drop_duplicates().copy()
```

After removing duplicates, the dataset contains **500 rows and 9
original columns**.

### 5.2 Handle missing values

After duplicate removal, the missing-value counts are:

  Column             Missing values
  ---------------- ----------------
  `quantity`                     12
  `city`                         12
  `payment_mode`                 12
  `rating`                       12

Cleaning decisions:

-   Fill missing `quantity` with its median (2), then convert it to
    integer.
-   Fill missing `city` and `payment_mode` with `Unknown`; this avoids
    guessing values.
-   Fill missing `rating` with the median (4) for the cleaned dataset.
-   For item-wise rating analysis and the rating histogram, use only the
    original non-missing ratings so that imputed ratings do not affect
    customer-rating results.

``` python
df["quantity"] = df["quantity"].fillna(df["quantity"].median()).astype(int)
df["city"] = df["city"].fillna("Unknown")
df["payment_mode"] = df["payment_mode"].fillna("Unknown")
df["rating"] = df["rating"].fillna(df["rating"].median())
```

### 5.3 Correct data types and standardize text

``` python
df["order_date"] = pd.to_datetime(df["order_date"])
df["quantity"] = df["quantity"].astype(int)
df["unit_price"] = pd.to_numeric(df["unit_price"])
df["rating"] = pd.to_numeric(df["rating"])

df["city"] = df["city"].str.strip().str.title()
df["payment_mode"] = df["payment_mode"].str.strip().str.title()
df["item_name"] = df["item_name"].str.strip()
df["category"] = df["category"].str.strip().str.title()
```

`str.strip()` removes extra spaces. `str.title()` standardizes
capitalization for city and payment names.

### 5.4 Create calculated columns

`total_amount` is calculated as quantity multiplied by unit price. The
`month` column stores the year and month in `YYYY-MM` format, which
sorts chronologically.

``` python
df["total_amount"] = df["quantity"] * df["unit_price"]
df["month"] = df["order_date"].dt.to_period("M").astype(str)
```

### 5.5 Validate the cleaned dataset

``` python
print("Final shape:", df.shape)
print("Missing values:\n", df.isnull().sum())
print("Duplicate rows:", df.duplicated().sum())
```

Expected validation result: **500 rows, 11 columns, no remaining missing
values, and zero duplicate rows.**

## 6. Business Questions and Analysis

### 6.1 Total revenue

``` python
total_revenue = df["total_amount"].sum()
print(total_revenue)
```

**Result: ₹171,000**

### 6.2 Total orders

``` python
total_orders = df["order_id"].nunique()
print(total_orders)
```

**Result: 500 unique orders**

### 6.3 Average order value (AOV)

``` python
average_order_value = total_revenue / total_orders
print(average_order_value)
```

**Result: ₹342**

Formula: `Average Order Value = Total Revenue / Number of Unique Orders`

### 6.4 Top five items by quantity sold

``` python
top_items_quantity = (
    df.groupby("item_name")["quantity"]
      .sum()
      .sort_values(ascending=False)
      .head(5)
)
print(top_items_quantity)
```

  Item            Quantity sold
  ------------- ---------------
  Green Tea                 164
  Paneer Wrap               142
  Masala Chai               136
  Brownie                   136
  Cold Coffee               134

### 6.5 Top five items by revenue

``` python
top_items_revenue = (
    df.groupby("item_name")["total_amount"]
      .sum()
      .sort_values(ascending=False)
      .head(5)
)
print(top_items_revenue)
```

  Item            Revenue
  ------------- ---------
  Paneer Wrap     ₹26,980
  Cold Coffee     ₹24,120
  Cheesecake      ₹20,020
  Cappuccino      ₹19,520
  Brownie         ₹17,680

### 6.6 Highest-earning category

``` python
category_revenue = (
    df.groupby("category")["total_amount"]
      .sum()
      .sort_values(ascending=False)
)
print(category_revenue)
```

  Category     Revenue
  ---------- ---------
  Snacks       ₹56,180
  Coffee       ₹54,200
  Dessert      ₹37,700
  Tea          ₹22,920

**Highest-earning category: Snacks (₹56,180).**

### 6.7 Highest-earning city

``` python
city_revenue = (
    df.groupby("city")["total_amount"]
      .sum()
      .sort_values(ascending=False)
)
print(city_revenue)
```

  City          Revenue
  ----------- ---------
  Surat         ₹46,840
  Ahmedabad     ₹45,910
  Vadodara      ₹38,910
  Rajkot        ₹34,860
  Unknown        ₹4,480

**Highest-earning city: Surat (₹46,840).**

### 6.8 Month-by-month sales

``` python
monthly_sales = df.groupby("month")["total_amount"].sum()
print(monthly_sales)
```

  Month       Revenue
  --------- ---------
  2026-01     ₹20,230
  2026-02     ₹13,130
  2026-03     ₹18,160
  2026-04     ₹14,080
  2026-05     ₹14,170
  2026-06     ₹14,090
  2026-07     ₹13,940
  2026-08     ₹19,040
  2026-09     ₹12,460
  2026-10     ₹13,760
  2026-11     ₹17,940

**Highest-sales month: January 2026 (₹20,230).**\
**Lowest-sales month: September 2026 (₹12,460).**

### 6.9 Most-used payment mode

``` python
payment_counts = df["payment_mode"].value_counts()
print(payment_counts)
```

  Payment mode     Orders
  -------------- --------
  Upi                 248
  Card                128
  Cash                112
  Unknown              12

**Most-used payment mode: UPI (248 orders).**

### 6.10 Highest and lowest average item ratings

Use the original ratings before filling missing values. This prevents
imputed ratings from being treated as actual customer feedback.

``` python
rating_data = pd.read_excel("cafe_sales.xlsx", sheet_name="cafe_sales")
rating_data = rating_data.drop_duplicates()

item_ratings = (
    rating_data.groupby("item_name")["rating"]
      .mean()
      .sort_values(ascending=False)
)

print(item_ratings)
print("Highest:", item_ratings.idxmax(), item_ratings.max())
print("Lowest:", item_ratings.idxmin(), item_ratings.min())
```

-   **Highest average rating:** Cold Coffee --- approximately 3.74 / 5.
-   **Lowest average rating:** Espresso --- approximately 3.05 / 5.

## 7. Data Visualization

The following four charts are required by the project brief.

### 7.1 Bar chart --- Top five items by quantity

``` python
top5 = (
    df.groupby("item_name")["quantity"]
      .sum()
      .sort_values(ascending=False)
      .head(5)
)

plt.figure(figsize=(9, 5))
plt.bar(top5.index, top5.values)
plt.title("Top 5 Best-Selling Items")
plt.xlabel("Item Name")
plt.ylabel("Quantity Sold")
plt.xticks(rotation=30)
plt.tight_layout()
plt.show()
```

### 7.2 Line chart --- Monthly sales

``` python
monthly_sales = df.groupby("month")["total_amount"].sum()

plt.figure(figsize=(10, 5))
plt.plot(monthly_sales.index, monthly_sales.values, marker="o")
plt.title("Monthly Sales Analysis")
plt.xlabel("Month")
plt.ylabel("Total Sales (Rs.)")
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

### 7.3 Pie chart --- Payment modes

``` python
payment_counts = df["payment_mode"].value_counts()

plt.figure(figsize=(7, 7))
plt.pie(payment_counts.values, labels=payment_counts.index, autopct="%1.1f%%")
plt.title("Payment Mode Distribution")
plt.tight_layout()
plt.show()
```

### 7.4 Histogram --- Customer ratings

``` python
original_ratings = rating_data["rating"].dropna()

plt.figure(figsize=(8, 5))
plt.hist(original_ratings, bins=np.arange(0.5, 6.5, 1), edgecolor="black")
plt.title("Customer Ratings Distribution")
plt.xlabel("Customer Rating")
plt.ylabel("Number of Ratings")
plt.xticks([1, 2, 3, 4, 5])
plt.tight_layout()
plt.show()
```

## 8. Key Findings

1.  The café generated **₹171,000** in total sales across **500 unique
    orders**.
2.  **Green Tea** was the best-selling item by quantity, with 164 units
    sold.
3.  **Paneer Wrap** generated the highest item revenue at **₹26,980**.
4.  **Surat** was the highest-earning city, generating **₹46,840**.
5.  **Cold Coffee** had the highest average rating (approximately 3.74),
    while **Espresso** had the lowest (approximately 3.05).

## 9. Business Suggestions

1.  **Maintain stock:** Keep sufficient stock of popular items such as
    Green Tea and Paneer Wrap to meet demand.
2.  **Improve product quality:** Review customer feedback and improve
    Espresso, which has the lowest average rating.
3.  **Plan promotions:** September had the lowest monthly sales in this
    dataset. Consider targeted offers during slower sales periods and
    monitor their impact.

## 10. Export the Cleaned Dataset

``` python
df.to_csv("cleaned_cafe_sales.csv", index=False)
print("Cleaned dataset saved successfully.")
```

For Google Colab, download the CSV with:

``` python
from google.colab import files
files.download("cleaned_cafe_sales.csv")
```

## 11. Final Submission Checklist

-   [ ] Submit source code (`.ipynb` or `.py`).
-   [ ] Submit cleaned dataset (`cleaned_cafe_sales.csv`).
-   [ ] Include screenshots of all four charts.
-   [ ] Record a 5--7 minute project explanation video.
-   [ ] Check that the notebook runs from beginning to end without
    errors.
-   [ ] Be prepared to explain cleaning decisions, Pandas operations,
    analysis results, and chart choices.

## 12. Important Notes and Assumptions

-   Revenue is calculated from `quantity × unit_price` after filling
    missing quantity values with the median. Therefore, revenue includes
    estimated quantities for rows where quantity was originally missing.
-   Missing city and payment-mode values are labelled `Unknown`; their
    revenue and counts are retained in the analysis.
-   Average item ratings and the rating histogram use only the original
    non-missing ratings, not the median-filled values.
-   `order_id` is counted using unique values (`nunique()`).
-   The monthly analysis covers January to November 2026, matching the
    dates present in the supplied workbook.
-   These findings describe this dataset and should not be treated as
    proof of causes behind sales or customer ratings.
