

This document provides a comprehensive guide to understanding the `03_Marketing_Analysis_Tables.py` script. The script is designed to generate a PDF report containing marketing analysis data extracted from a MySQL database. The report includes tables and explanations for underperforming products, demographic performance, poorly converting products, and marketing channel effectiveness.

## Table of Contents
1. [Script Overview](#script-overview)
2. [Flowchart](#flowchart)
3. [Code Explanation](#code-explanation)
   - [Imports](#imports)
   - [create_pdf_report()](#create_pdf_report)
   - [create_table()](#create_table)
4. [Usage](#usage)
5. [Conclusion](#conclusion)

---

## Script Overview

The script connects to a MySQL database, retrieves marketing data, and generates a PDF report using the `ReportLab` library. The report is structured into multiple pages, each containing tables and explanatory text for different marketing metrics.

### Key Features:
- **MySQL Integration**: Connects to a MySQL database to fetch marketing data.
- **PDF Generation**: Uses `ReportLab` to create a multi-page PDF report.
- **Data Analysis**: Includes analysis of underperforming products, demographic performance, poorly converting products, and marketing channel effectiveness.

---

## Flowchart

```plaintext
Start
  │
  ├── Connect to MySQL Database
  │
  ├── Create Output Directory
  │
  ├── Set Up PDF Document
  │
  ├── Add Title Page
  │   ├── Add Main Title and Subtitle
  │   ├── Add Footer (Date and Reporter)
  │   └── Add Footnote
  │
  ├── Add Page 2: Product & Demographic Analysis
  │   ├── Query Underperforming Products
  │   ├── Query Demographic Performance
  │   └── Add Tables and Explanations
  │
  ├── Add Page 3: Poorly Converting Products
  │   ├── Query Badly Marketed Products
  │   └── Add Table and Explanation
  │
  ├── Add Page 4: Marketing Channel Effectiveness
  │   ├── Query Best Performing Channels
  │   ├── Query Underperforming Channels
  │   └── Add Tables and Explanations
  │
  ├── Build PDF
  │
  └── End
```

---

## Code Explanation

### Imports

```python
import os
import datetime
import mysql.connector
import pandas as pd
from reportlab.lib.pagesizes import letter
from reportlab.platypus import (
    SimpleDocTemplate,
    Table,
    TableStyle,
    Paragraph,
    Spacer,
    PageBreak,
    HRFlowable
)
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.lib import colors
```

- **os**: Used for directory and file path operations.
- **datetime**: Used to get the current date for the report.
- **mysql.connector**: Used to connect to and query the MySQL database.
- **pandas**: Used to manipulate data before creating tables.
- **reportlab**: Used to generate the PDF report. Key components include:
  - `SimpleDocTemplate`: The main document template.
  - `Table`: Used to create tables in the PDF.
  - `TableStyle`: Used to style tables.
  - `Paragraph`: Used to add text with specific styles.
  - `Spacer`: Used to add vertical space.
  - `PageBreak`: Used to start a new page.
  - `HRFlowable`: Used to add horizontal rules.

---

### `create_pdf_report()`

This function is the main driver of the script. It connects to the MySQL database, retrieves data, and generates the PDF report.

#### Key Steps:
1. **MySQL Connection**:
   ```python
   conn = mysql.connector.connect(
       host="localhost",
       user="root",
       password="456123",
       database="ShopEasy"
   )
   cursor = conn.cursor()
   ```
   - Connects to the MySQL database using the provided credentials.

2. **Output Directory Setup**:
   ```python
   output_dir = "../results"
   os.makedirs(output_dir, exist_ok=True)
   output_path = os.path.join(output_dir, "Marketing_Analysis_SQL__Table.pdf")
   ```
   - Creates an output directory if it doesn't exist and sets the output file path.

3. **PDF Document Setup**:
   ```python
   doc = SimpleDocTemplate(
       output_path,
       pagesize=letter,
       rightMargin=40,
       leftMargin=40,
       topMargin=70,
       bottomMargin=60
   )
   elements = []
   styles = getSampleStyleSheet()
   ```
   - Initializes the PDF document with specific margins and page size.
   - `elements` is a list that will hold all the content (tables, paragraphs, etc.) for the PDF.

4. **Custom Styles**:
   ```python
   styles.add(ParagraphStyle(
       name="ReportTitle",
       fontSize=36,
       leading=42,
       alignment=1,  # Centered
       spaceAfter=14,
       fontName="Helvetica-Bold"
   ))
   ```
   - Adds custom styles for the report title, subtitle, and other text elements.

5. **Title Page**:
   - Adds a title, subtitle, horizontal rule, and footer (date and reporter) to the first page.

6. **Page 2: Product & Demographic Analysis**:
   - Queries underperforming products and demographic performance data.
   - Adds tables and explanations for each section.

7. **Page 3: Poorly Converting Products**:
   - Queries products with high engagement but low conversion rates.
   - Adds a table and explanation.

8. **Page 4: Marketing Channel Effectiveness**:
   - Queries best and underperforming marketing channels.
   - Adds tables and explanations for each section.

9. **Build PDF**:
   ```python
   doc.build(elements)
   ```
   - Finalizes and saves the PDF document.

---

### `create_table()`

This helper function creates styled tables from the data fetched from the database.

```python
def create_table(data, columns):
    df = pd.DataFrame(data, columns=columns)
    table_data = [df.columns.tolist()] + df.values.tolist()
    
    table = Table(table_data, hAlign="CENTER")
    table_style = TableStyle([
        ('BACKGROUND', (0,0), (-1,0), colors.HexColor('#4F81BD')),
        ('TEXTCOLOR', (0,0), (-1,0), colors.whitesmoke),
        ('ALIGN', (0,0), (-1,-1), 'CENTER'),
        ('FONTNAME', (0,0), (-1,0), 'Helvetica-Bold'),
        ('FONTSIZE', (0,0), (-1,0), 9),
        ('BOTTOMPADDING', (0,0), (-1,0), 8),
        ('BACKGROUND', (0,1), (-1,-1), colors.HexColor('#F7F7F7')),
        ('GRID', (0,0), (-1,-1), 0.5, colors.black),
        ('FONTSIZE', (0,1), (-1,-1), 8),
    ])
    table.setStyle(table_style)
    return table
```

- **data**: The data to be displayed in the table.
- **columns**: The column headers for the table.
- **df**: A Pandas DataFrame is created from the data and columns.
- **table_data**: Combines the column headers and data into a single list.
- **Table**: Creates a `ReportLab` table object.
- **TableStyle**: Applies styling to the table, including background colors, text alignment, and grid lines.

---

## Usage

1. **Prerequisites**:
   - Ensure MySQL is running and the `ShopEasy` database is accessible.
   - Install required Python packages:
     ```bash
     pip install mysql-connector-python pandas reportlab
     ```

2. **Run the Script**:
   ```bash
   python 03_Marketing_Analysis_Tables.py
   ```

3. **Output**:
   - The script will generate a PDF report in the `../results` directory named `Marketing_Analysis_SQL__Table.pdf`.

---

## Conclusion

This script is a powerful tool for generating detailed marketing analysis reports. By connecting to a MySQL database and using `ReportLab` for PDF generation, it provides a seamless way to visualize and analyze marketing data. The modular design allows for easy extension and customization, making it suitable for various marketing analysis needs.

For further improvements, consider adding more dynamic queries, additional visualizations, or integrating with other data sources.