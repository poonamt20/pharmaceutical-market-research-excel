# Pharmaceutical Market Research & Drug Price Analysis Using Excel

## Project Overview
This project analyses a sample pharmaceutical product dataset using Microsoft Excel. It focuses on cleaning inconsistent product information, validating listed prices and availability, analysing product categories and presenting the findings through an interactive-style Excel dashboard.

The dataset contains fictional sample records created for learning and portfolio purposes. The prices do not represent verified market prices.

## Objectives
- Clean and standardise pharmaceutical product information.
- Identify missing, invalid and duplicate records.
- Validate listed prices and calculate price per unit.
- Analyse product availability and category-wise pricing.
- Build an Excel dashboard to present key findings.

## Dataset
- **Raw records:** 42
- **Records after duplicate removal:** 38
- **Columns:** 15
- **Tool:** Microsoft Excel

The dataset includes generic names, brand names, strength, dosage form, pack size, manufacturer, source name, listed price, availability, collection date, city and product category.

## Tools & Excel Features
- Microsoft Excel
- Data Cleaning and Standardisation
- Excel Formulas and Functions
- Data Validation
- Conditional Checks
- PivotTables
- Charts and Dashboard Design

## Project Workflow

### 1. Data Cleaning
- Standardised generic and brand names.
- Corrected inconsistent strength and dosage form formats.
- Standardised manufacturer names and product categories.
- Converted pack sizes and listed prices into usable numeric values.
- Standardised product availability labels.

### 2. Data Validation
- Identified missing and invalid listed prices.
- Flagged zero and negative prices.
- Checked invalid pack sizes and collection dates.
- Compared calculated price per unit with the provided unit price.
- Identified duplicate records and removed repeated entries from the cleaned dataset.
- Maintained a separate validation log to document data-quality issues and actions.

### 3. Data Analysis
Created PivotTables to analyse:
- Average listed price by product category.
- Product availability distribution.

### 4. Dashboard
Developed an Excel dashboard featuring:
- Total product records
- Available products
- Unavailable products
- Average listed price
- Product availability chart
- Category-wise average price chart
- Key business insights

## Key Findings

- **38** records remained after duplicate removal.
- **33 products (86.84%)** were marked as available.
- **5 products (13.16%)** were marked as unavailable.
- The average positive listed price was **₹54.07**.
- Vitamin Supplements had the highest category average listed price at **₹103.75**.
- Allergy products had the lowest category average listed price at **₹17.00**.

## Files in the Workbook
- `Raw_Data` – Original dataset.
- `Cleaned_Data` – Cleaned and standardised dataset.
- `Validation_Log` – Data-quality issues and actions taken.
- `Analysis` – KPI calculations.
- `Pivot_Summary` – PivotTable summaries.
- `Dashboard` – Final visual presentation.

## Note
This is an Excel-based portfolio project using synthetic sample data. The findings demonstrate data-cleaning and analysis techniques and should not be interpreted as actual pharmaceutical market research.

## Author
Created as a data analytics portfolio project using Microsoft Excel.
