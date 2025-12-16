# Sales Data Cleaning Project

## Overview
This project demonstrates real-world data cleaning and feature engineering on a raw sales dataset. The dataset contained issues such as missing values, inconsistent formatting, duplicates, and mixed date formats. The goal was to clean the data and prepare it for analysis.

## Skills Demonstrated
- Pandas data manipulation (`apply`, `groupby`, `merge`)
- Handling missing values for numeric and string columns
- Using `lambda` functions for conditional transformations
- String cleaning with `.strip()` and `.lower()`
- Date parsing and feature creation (`order_month`)
- Creating new columns (`total_price`, `high_value_order`)

## Dataset
The dataset simulates sales transactions with the following columns:
- `Order ID`
- `Customer Name`
- `Customer Type`
- `Product`
- `Category`
- `Quantity`
- `Unit Price`
- `Order Date`
- `Region`
- `Payment Method`

**Note:** The dataset is generated for learning purposes.

## Cleaning Steps
1. Standardized column names (`snake_case`)
2. Converted data types (dates, numbers)
3. Handled missing values:
   - Numeric columns: replaced with mean
   - Strings: forward/backward fill or set to `'Unknown'`
4. Removed duplicates
5. Standardized categorical values
6. Created new features:
   - `total_price = quantity * unit_price`
   - `order_month`
   - `high_value_order` flag for orders > 2000

## Outcome
- The cleaned dataset is now ready for analysis and visualization.
- This notebook can be used as a template for real-world data cleaning tasks.

## How to Run
1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/sales_data_cleaning.git
