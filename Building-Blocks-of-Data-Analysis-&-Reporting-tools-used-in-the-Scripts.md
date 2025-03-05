
This document serves as an appendix to explain the core components, functions, and methodologies used across the scripts for database interaction, data analysis, and PDF reporting. Each section includes syntax examples and practical use cases.

---

## Table of Contents
1. [Database Connectivity](#database-connectivity)
2. [Data Handling with Pandas](#data-handling-with-pandas)
3. [PDF Generation with ReportLab](#pdf-generation-with-reportlab)
4. [Text Processing (Sentiment Analysis)](#text-processing-sentiment-analysis)
5. [Error Handling & Best Practices](#error-handling--best-practices)

---

## Database Connectivity

### 1. **MySQL Connection with `mysql.connector`**
Used for direct MySQL database interactions.

#### Syntax:
```python
import mysql.connector

conn = mysql.connector.connect(
    host="localhost",
    user="root",
    password="456123",
    database="ShopEasy"
)
cursor = conn.cursor()

# Execute a query
cursor.execute("SELECT * FROM products")
results = cursor.fetchall()

# Close connections
cursor.close()
conn.close()
```

#### Example (Query Execution):
```python
cursor.execute("SELECT ProductName FROM products LIMIT 5")
products = cursor.fetchall()  # Returns tuples: [("Product1",), ("Product2",), ...]
```

---

### 2. **SQLAlchemy Engine**
Used for advanced database operations and DataFrame integration.

#### Syntax:
```python
from sqlalchemy import create_engine

engine = create_engine("mysql+mysqlconnector://root:456123@localhost/ShopEasy")

# Execute a query and load into DataFrame
df = pd.read_sql("SELECT * FROM customer_journey", engine)
```

#### Example (Parameterized Query):
```python
query = """
    SELECT * 
    FROM customer_reviews 
    WHERE Rating > %s
"""
df = pd.read_sql(query, engine, params=(3,))
```

---

## Data Handling with Pandas

### 1. **DataFrame Creation from SQL**
Convert SQL results into structured DataFrames.

#### Syntax:
```python
import pandas as pd

# From SQL query
df = pd.read_sql("SELECT ProductID, ProductName FROM products", engine)

# From raw data
data = [(1, "Product A"), (2, "Product B")]
df = pd.DataFrame(data, columns=["ProductID", "ProductName"])
```

#### Example (Aggregation):
```python
df = pd.read_sql("""
    SELECT ProductID, COUNT(*) AS Purchases 
    FROM customer_journey 
    GROUP BY ProductID
""", engine)
```

---

### 2. **Data Iteration**
Process DataFrame rows to generate insights.

#### Syntax:
```python
for _, row in df.iterrows():
    print(row["ProductName"], row["Rating"])
```

#### Example (Recommendation Generation):
```python
recommendations = []
for _, row in df.iterrows():
    if row["Rating"] < 3:
        recommendations.append(f"Improve {row['ProductName']} (Rating: {row['Rating']})")
```

---

## PDF Generation with ReportLab

### 1. **Document Setup**
Initialize a PDF document and define styles.

#### Syntax:
```python
from reportlab.lib.pagesizes import letter
from reportlab.platypus import SimpleDocTemplate, Paragraph
from reportlab.lib.styles import getSampleStyleSheet

doc = SimpleDocTemplate("report.pdf", pagesize=letter)
elements = []
styles = getSampleStyleSheet()

# Custom style
styles.add(ParagraphStyle(
    name="CustomHeading",
    fontSize=14,
    textColor="navy",
    spaceAfter=12
))
```

#### Example (Title Page):
```python
elements.append(Paragraph("ShopEasy Report", styles["Title"]))
elements.append(Spacer(1, 20))  # 20 units vertical space
```

---

### 2. **Tables and Styling**
Create structured tables with headers and alternating colors.

#### Syntax:
```python
from reportlab.platypus import Table, TableStyle

data = [["Product", "Sales"], ["A", "100"], ["B", "200"]]
table = Table(data)
table.setStyle(TableStyle([
    ('BACKGROUND', (0,0), (-1,0), colors.blue),
    ('TEXTCOLOR', (0,0), (-1,0), colors.white),
    ('GRID', (0,0), (-1,-1), 1, colors.black)
]))

elements.append(table)
```

#### Example (Dynamic Table from DataFrame):
```python
df = pd.read_sql("SELECT * FROM products", engine)
data = [df.columns.tolist()] + df.values.tolist()
table = Table(data)
elements.append(table)
```

---

## Text Processing (Sentiment Analysis)

### 1. **Sentiment Scoring with TextBlob**
Analyze text sentiment in reviews.

#### Syntax:
```python
from textblob import TextBlob

review = "This product is terrible!"
blob = TextBlob(review)
sentiment = blob.sentiment  # Returns (polarity, subjectivity)
```

#### Example (Batch Analysis):
```python
reviews = ["Great product!", "Not worth the money."]
sentiments = [TextBlob(text).sentiment.polarity for text in reviews]
average_polarity = sum(sentiments) / len(sentiments)
```

---

## Error Handling & Best Practices

### 1. **Graceful Connection Closing**
Ensure database connections are always closed.

#### Syntax:
```python
try:
    conn = mysql.connector.connect(...)
    cursor = conn.cursor()
    # Execute queries
except Exception as e:
    print(f"Error: {e}")
finally:
    if 'cursor' in locals(): cursor.close()
    if 'conn' in locals(): conn.close()
```

---

### 2. **Parameterized Queries**
Prevent SQL injection and improve readability.

#### Syntax:
```python
# Correct
cursor.execute("SELECT * FROM users WHERE username = %s", (user_input,))

# Avoid
cursor.execute(f"SELECT * FROM users WHERE username = '{user_input}'")
```

---

### 3. **Modular Code Design**
Reuse components like PDF table generation.

#### Example (Reusable Table Function):
```python
def create_styled_table(df, header_color=colors.blue):
    data = [df.columns.tolist()] + df.values.tolist()
    table = Table(data)
    table.setStyle(TableStyle([
        ('BACKGROUND', (0,0), (-1,0), header_color),
        ('GRID', (0,0), (-1,-1), 1, colors.black)
    ]))
    return table
```

---

## Appendix: Frequently Used Methods

| **Component**       | **Method/Function**          | **Description**                                                                 |
|----------------------|-------------------------------|---------------------------------------------------------------------------------|
| **MySQL Connector**  | `cursor.execute(query)`       | Executes a SQL query.                                                           |
|                      | `cursor.fetchall()`           | Retrieves all rows from the query result.                                       |
| **Pandas**           | `pd.read_sql(query, engine)`  | Executes a SQL query and returns a DataFrame.                                   |
|                      | `df.to_sql(table, engine)`    | Writes a DataFrame to a SQL database table.                                     |
| **ReportLab**        | `SimpleDocTemplate.build()`   | Generates the final PDF document.                                               |
|                      | `Table(data, colWidths=None)` | Creates a table from a 2D list.                                                 |
| **TextBlob**         | `TextBlob(text).sentiment`    | Returns a named tuple with `polarity` (-1 to 1) and `subjectivity` (0 to 1).   |

---

This guide provides a foundational understanding of the tools and techniques used across the scripts. For deeper exploration, refer to the official documentation of [Pandas](https://pandas.pydata.org/), [ReportLab](https://www.reportlab.com/), and [TextBlob](https://textblob.readthedocs.io/).