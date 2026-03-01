# Web Scraping and Data Analysis of PROFECO Open Data

## Overview

This project consists of a large-scale web scraping and data preprocessing pipeline built to extract, clean, and analyze open data published by the Mexican consumer protection agency (PROFECO).

The final dataset contains:

**1,564,352 rows × 10 columns**

---

## Data Source

- 11 PHP open-data links
- Approximately 50 Excel files per URL
- Compressed `.rar` file provided
- Product-level structured data

---

## Technologies Used

- pandas  
- requests  
- BeautifulSoup  
- rarfile  
- glob  
- matplotlib  
- scipy.stats  
- unidecode  

---

## Methodology

### 1. Data Extraction
- Scraped PHP endpoints
- Downloaded Excel files
- Extracted compressed archives

### 2. Data Cleaning and Standardization
- Standardized column names
- Normalized text fields
- Handled missing values
- Unified category labels

### 3. Data Integration
- Merged 550+ Excel files
- Final dataset: **1.56M observations**

### 4. Statistical Analysis
- Descriptive statistics
- Skewness and kurtosis
- Price distribution visualization

---

## Disclaimer

This project was developed for academic purposes.
