# **ShopEasy Customer Behavior Analytics - GitHub Wiki**

## **Table of Contents**
- [[Overview](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#overview)](#overview)
- [[Setup Instructions](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#setup-instructions)](#setup-instructions)
- [[Data Analysis Functions](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#data-analysis-functions)](#data-analysis-functions)
  - [[Customer Trends Analysis](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#customer-trends-analysis)](#customer-trends-analysis)
  - [[Segment Performance Analysis](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#segment-performance-analysis)](#segment-performance-analysis)
  - [[Purchase Drivers Analysis](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#purchase-drivers-analysis)](#purchase-drivers-analysis)
  - [[Customer Review Analysis](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#customer-review-analysis)](#customer-review-analysis)
- [[Generating the PDF Report](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#generating-the-pdf-report)](#generating-the-pdf-report)
- [[Future Improvements](https://chatgpt.com/c/67c8ca29-4f70-8004-a8ba-d40c97b6db41#future-improvements)](#future-improvements)

---

## **Overview**
The **ShopEasy Customer Behavior Analytics** project is designed to analyze customer interactions, sales patterns, and engagement trends using MySQL, Python (Pandas, SQLAlchemy), and ReportLab for report generation.

### **Key Features:**
✅ Analyzes customer journeys, product performance, and customer retention.  
✅ Uses SQL queries to extract and process data.  
✅ Performs sentiment analysis on customer reviews.  
✅ Generates a professional **PDF report** summarizing insights and strategic recommendations.

---

## **Setup Instructions**

### **1. Prerequisites**
Before running the script, ensure you have the following installed:
- Python 3.x
- MySQL Database (`ShopEasy`)
- Required Python Libraries:
  ```sh
  pip install pandas sqlalchemy mysql-connector-python textblob reportlab
  ```

### **2. Database Connection**
Modify the database credentials in the script if needed:
```python
engine = create_engine('mysql+mysqlconnector://root:456123@localhost/ShopEasy')
```

---

## **Data Analysis Functions**

### **Customer Trends Analysis**
This function analyzes product popularity, top-performing regions, and customer retention.
```python
def analyze_customer_trends():
    product_query = """
    SELECT p.ProductName, COUNT(cj.JourneyID) AS Total_Interactions
    FROM customer_journey cj
    JOIN products p ON cj.ProductID = p.ProductID
    GROUP BY p.ProductName
    ORDER BY Total_Interactions DESC
    LIMIT 5;
    """
    top_products = pd.read_sql(product_query, engine)
    return top_products
```
**🔹 Insights Gained:**
- Identifies top 5 products based on user engagement.
- Determines key purchasing regions and customer retention rates.

---

### **Segment Performance Analysis**
This function analyzes demographic-based performance (Age, Gender, Country).
```python
def analyze_segment_performance():
    demographics_query = """
    SELECT Gender, COUNT(*) AS Total_Customers FROM customers GROUP BY Gender;
    """
    demographics = pd.read_sql(demographics_query, engine)
    return demographics
```
**🔹 Insights Gained:**
- Tracks conversion rates by different demographic segments.
- Helps refine marketing strategies for targeted audiences.

---

### **Purchase Drivers Analysis**
Examines product conversion rates and content effectiveness.
```python
def analyze_purchase_drivers():
    product_query = """
    SELECT p.ProductName, COUNT(cj.CustomerID) AS Unique_Customers
    FROM customer_journey cj
    JOIN products p ON cj.ProductID = p.ProductID
    GROUP BY p.ProductName
    ORDER BY Unique_Customers DESC;
    """
    product_conversions = pd.read_sql(product_query, engine)
    return product_conversions
```
**🔹 Insights Gained:**
- Identifies the most influential marketing content.
- Highlights best-selling products with high conversion rates.

---

### **Customer Review Analysis**
Uses TextBlob sentiment analysis to categorize customer reviews.
```python
def analyze_reviews():
    reviews_query = """
    SELECT r.ProductID, p.ProductName, r.ReviewText FROM customer_reviews r
    JOIN products p ON r.ProductID = p.ProductID;
    """
    reviews = pd.read_sql(reviews_query, engine)
    return reviews
```
**🔹 Insights Gained:**
- Detects positive, neutral, and negative sentiment trends.
- Helps businesses improve product and service quality.

---

## **Generating the PDF Report**
The script automatically compiles analysis results into a structured **PDF report**.

```python
def generate_pdf_report():
    doc = SimpleDocTemplate("../results/ShopEasy_Final_Report.pdf", pagesize=letter)
    story = []
    story.append(Paragraph("ShopEasy - Customer Behavior Report", header_style))
    doc.build(story)
```

### **📌 PDF Includes:**
✅ Customer Trends & Retention  
✅ Demographic Performance  
✅ Purchase Drivers & Engagement Analysis  
✅ Sentiment Analysis of Customer Reviews  
✅ **Strategic Recommendations** for improving business decisions  

---

## **Future Improvements**
🔹 **Enhanced Data Visualization**: Integrate Matplotlib/Seaborn for richer visual insights.  
🔹 **Interactive Dashboards**: Build a web-based UI with Dash or Streamlit.  
🔹 **Real-time Analysis**: Implement data pipelines for continuous updates.  

This GitHub Wiki serves as a comprehensive guide for running and understanding the **ShopEasy Customer Behavior Analytics** project. 🚀