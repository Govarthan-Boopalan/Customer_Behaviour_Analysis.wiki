# Home

Welcome to the **Customer Behavior Analytics Data Insertion Script** wiki! This wiki provides a detailed breakdown of the script used to process and insert customer data into a MySQL database.

## **Contents**
- [[Introduction](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#introduction)](#introduction)
- [[Process Flow](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#process-flow)](#process-flow)
- [[Code Breakdown](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#code-breakdown)](#code-breakdown)
  - [[Importing Libraries](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#importing-libraries)](#importing-libraries)
  - [[Reading Data](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#reading-data)](#reading-data)
  - [[Data Cleaning](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#data-cleaning)](#data-cleaning)
  - [[Connecting to MySQL](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#connecting-to-mysql)](#connecting-to-mysql)
  - [[Creating Tables](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#creating-tables)](#creating-tables)
  - [[Inserting Data](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#inserting-data)](#inserting-data)
  - [[Finalizing & Committing](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#finalizing--committing)](#finalizing--committing)
- [[Summary & Improvements](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#summary--improvements)](#summary--improvements)

---

## **Introduction**
This script processes customer behavior data and stores it in a MySQL database. The main objectives are:
- Load customer-related data from CSV files.
- Set up a MySQL database (`ShopEasy`) and create tables.
- Clean and format the data before storing it.
- Insert the cleaned data into the database using Python and SQL.

---

## **Process Flow**
```plaintext
     Start
       |
 Read Data from CSV Files
       |
 Clean and Format Data
       |
 Connect to MySQL Database
       |
 Create Tables in Database
       |
 Insert Data into Tables
       |
 Commit Changes & Finish
       |
      End
```

---

## **Code Breakdown**
### **Importing Libraries**
```python
import pandas as pd
from sqlalchemy import create_engine, text
import mysql.connector
```
- `pandas`: Handles data manipulation.
- `sqlalchemy`: Connects to MySQL using Python.
- `mysql.connector`: Direct database interaction.

### **Reading Data**
```python
customer_journeyDf = pd.read_csv("../data/customer_journey.csv")
customer_reviewsDf = pd.read_csv("../data/customer_reviews.csv")
customersDf = pd.read_csv("../data/customers.csv")
engagement_dataDf = pd.read_csv("../data/engagement_data.csv")
geographyDf = pd.read_csv("../data/geography.csv")
productsDf = pd.read_csv("../data/products.csv")
```
Each dataset is loaded into a Pandas DataFrame for processing.

### **Data Cleaning**
#### Handling Missing Data & Formatting
```python
customer_journeyDf['Duration'] = customer_journeyDf['Duration'].fillna(0)
customer_journeyDf['Stage'] = customer_journeyDf['Stage'].str.lower()
customer_journeyDf['Action'] = customer_journeyDf['Action'].str.lower()
customer_journeyDf = customer_journeyDf.drop_duplicates()
```
- `fillna(0)`: Replaces missing values.
- `.str.lower()`: Standardizes text format.
- `.drop_duplicates()`: Removes repeated records.

#### Splitting and Converting Data
```python
engagement_dataDf[['Views', 'Clicks']] = engagement_dataDf['ViewsClicksCombined'].str.split('-', expand=True).astype(int)
engagement_dataDf = engagement_dataDf.drop(columns=['ViewsClicksCombined'])
```
- **Splitting Data**: Separates `ViewsClicksCombined` into `Views` and `Clicks`.
- **Type Conversion**: Ensures both values are integers.

### **Connecting to MySQL**
```python
engine = create_engine("mysql+mysqlconnector://root:456123@localhost")
with engine.connect() as conn:
    conn.execute(text("CREATE DATABASE IF NOT EXISTS ShopEasy"))
engine = create_engine("mysql+mysqlconnector://root:456123@localhost/ShopEasy")
```
- **Establish Connection**: Connects Python to MySQL.
- **Create Database**: Ensures `ShopEasy` exists.

### **Creating Tables**
Example: Creating the `customers` table.
```python
cursor.execute("""
CREATE TABLE IF NOT EXISTS customers(
    CustomerID INT PRIMARY KEY,
    CustomerName VARCHAR(255),
    Email VARCHAR(255),
    Gender VARCHAR(10),
    Age INT,
    GeographyID INT
);
""")
```
- Ensures the table exists before creation.
- Defines appropriate data types.
- Uses a primary key for uniqueness.

### **Inserting Data**
```python
def insert_data(df, table_name, engine):
    df.to_sql(table_name, con=engine, if_exists="replace", index=False)
```
- `to_sql()`: Transfers DataFrame data to MySQL.
- `if_exists="replace"`: Updates existing data.

```python
for table_name, df in dfs.items():
    try:
        insert_data(df, table_name, engine)
        print(f"Data successfully inserted into {table_name}")
    except Exception as e:
        print(f"Error inserting data into {table_name}: {e}")
```
- Loops through all datasets and inserts them into the database.
- Handles errors during the process.

### **Finalizing & Committing**
```python
conn.commit()
print("Database and tables successfully set up.\n")
print("Rows inserted per table:\n"
      f"- customer_journey: {len(customer_journeyDf)}\n"
      f"- customer_reviews: {len(customer_reviewsDf)}\n"
      f"- customers: {len(customersDf)}\n"
      f"- engagement_data: {len(engagement_dataDf)}\n"
      f"- geography: {len(geographyDf)}\n"
      f"- products: {len(productsDf)}")

input("Press Enter to exit...")
```
- Commits changes to MySQL.
- Displays how many records were inserted.

---

## **Summary & Improvements**
### **What This Script Does Well**
- Cleans and prepares data before inserting it into MySQL.
- Automates database and table creation.
- Uses a structured approach for efficient data insertion.
- Includes basic error handling.

### **Possible Enhancements**
- **Batch Inserts**: Improve speed by inserting multiple records at once.
- **Logging**: Replace print statements with a log system.
- **Security Measures**: Use parameterized queries to prevent SQL injection.

---
