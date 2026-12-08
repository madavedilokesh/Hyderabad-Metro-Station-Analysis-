# 🚇 Hyderabad Metro Station Analysis

An end-to-end data analytics project focused on analyzing Hyderabad Metro station-level data to understand ticket revenue, passenger movement, operational performance, and customer experience.

---

## 🌐 Live Dashboard

Explore the interactive Hyderabad Metro Analysis Dashboard:

### 🚀 [View Live Dashboard](https://hyderabad-metro-analysis.streamlit.app/)

The dashboard provides insights into:
- Hyderabad Metro Overview
- Station-wise Ticket Revenue Analysis
- Passenger Movement Analysis
- Operational Performance
- Customer Experience & Station Performance

---

## 📌 Project Overview

The **Hyderabad Metro Station Analysis** project focuses on analyzing station-level metro data to understand **ticket revenue, passenger movement, operational performance, and customer experience**.

The project follows a complete data analytics workflow:

**Raw Data → Data Cleaning → Exploratory Data Analysis → Power BI Dashboard → Business Insights & Recommendations**

The main objective is to transform raw metro data into meaningful insights that can support better **revenue planning, resource allocation, operational efficiency, infrastructure planning, and passenger experience**.

---

## 🎯 Business Problem

Hyderabad Metro needs to efficiently manage passenger demand, ticket revenue, station infrastructure, and customer experience.

This project aims to answer questions such as:

- Which stations generate higher or lower ticket revenue?
- Which stations have higher passenger movement?
- How does ticket revenue vary across different periods?
- Which stations have higher customer complaints?
- How does waiting time vary across stations?
- What operational areas may require improvement?
- Where should management focus resources and infrastructure?

---

## 📂 Dataset

The dataset contains station-level information related to:

- Station Name / Address
- Ticket Revenue
- Passenger Entries
- Passenger Exits
- Total Passenger Movement
- Complaints
- Average Waiting Time
- Average Trip Time
- Train Delays
- Station Rating
- Day Type
- Direction
- Observation Date
- Station Facilities
- Other operational and environmental attributes

---

## 🧹 Data Cleaning

Python was used to clean and prepare the raw dataset.

### Major Data Cleaning Steps

1. Imported the required Python libraries.
2. Loaded the raw CSV dataset.
3. Checked dataset shape, columns, data types, and basic information.
4. Checked unique values for categorical variables.
5. Standardized column names.
6. Cleaned unwanted Unicode characters.
7. Converted date columns into proper datetime format.
8. Identified missing values using counts and percentages.
9. Checked and removed duplicate records.
10. Identified potential numerical outliers using box plots.
11. Used **station-wise median imputation** for selected numerical variables.
12. Used **station-wise mean imputation** for continuous numerical variables.
13. Used **station-wise mode imputation** for categorical variables.
14. Converted Ticket Revenue into the appropriate numerical format.
15. Used the **IQR
