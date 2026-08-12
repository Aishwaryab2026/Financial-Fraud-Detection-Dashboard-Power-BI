# Financial-Fraud-Detection-Dashboard-Power-BI

<p align="center">
  <img src="Fraud%20detection%20PowerBI%20banner.png" alt="Financial Fraud Detection Dashboard using Power BI" width="100%">
</p>

## 📊 Project Overview

This project focuses on analyzing financial transaction data and identifying patterns associated with fraudulent transactions using Microsoft Power BI.

The objective of the dashboard is to provide a simple and interactive view of transaction activity, fraud distribution, device usage, payment channels, and transaction trends over time.

The dashboard analyzes approximately 5 million transactions with a total transaction value of 1.79 billion. Out of the total transactions, approximately 0.18 million (3.59%) are identified as fraudulent, while 4.82 million (96.41%) are non-fraudulent transactions.

---

## 🎯 Project Objectives

The main objectives of this project are:

- Analyze the overall volume of financial transactions.
- Understand the total transaction amount.
- Compare fraudulent and non-fraudulent transactions.
- Identify which devices are associated with fraudulent transactions.
- Analyze fraud across different payment channels.
- Understand transaction trends over time.
- Provide interactive filters for exploring transaction patterns.

---

## 🛠️ Tools & Technologies Used

- **Power BI** – Dashboard development and data visualization
- **Power Query** – Data preparation and transformation
- **Kaggle** – Dataset source
- **Data Visualization** – Charts, KPI cards and interactive slicers

---

## 📂 Dataset

The dataset contains financial transaction information including:

### Transaction Details
- Transaction ID
- Timestamp
- Sender/Receiver accounts
- Transaction amount
- Transaction type

### Behavioral Features
- Time since last transaction
- Spending deviation score
- Velocity score
- Geo-anomaly score

### Metadata
- Location
- Device used
- Payment channel
- IP address
- Device hash

### Fraud Indicators
- Fraud indicator (`is_fraud`)
- Fraud type

---

## 🔍 Approach

### 1. Data Understanding

First, the dataset was examined to understand the available transaction, behavioral, metadata and fraud-related fields.

The main focus was placed on transaction volume, transaction amount, fraud status, device usage, payment channel and timestamp.

### 2. Data Preparation

The data was prepared in Power BI so that transaction records could be analyzed through different visualizations.

The timestamp field was used to analyze transaction activity over time, while categorical fields such as device and payment channel were used to compare fraud patterns.

### 3. KPI Development

The dashboard begins with key performance indicators:

- Total Transactions
- Total Transaction Amount
- Number of Devices Used

These KPIs provide an immediate overview of the scale of the transaction dataset.

### 4. Fraud Analysis

The `is_fraud` field was used to separate fraudulent and non-fraudulent transactions.

This comparison is important because the overall transaction volume alone does not indicate the level of fraud risk.

The dashboard shows:

- Non-fraudulent transactions: **4.82M (96.41%)**
- Fraudulent transactions: **0.18M (3.59%)**

This allows users to understand the proportion of suspicious transactions within the overall transaction population.

### 5. Fraud by Device

Fraudulent transactions were analyzed based on the device used.

The dashboard compares fraud transactions across:

- ATM
- POS
- Web
- Mobile

This comparison helps identify which device categories have higher volumes of fraudulent activity.

### 6. Fraud by Payment Channel

Fraud transactions were also analyzed across different payment channels:

- ACH
- Card
- UPI
- Wire Transfer

Comparing payment channels helps identify which transaction channels are associated with higher fraud volumes.

### 7. Transaction Trend Analysis

A time-based visualization was created using the transaction timestamp.

The dashboard provides a view of transaction activity across **2023 and 2024**.

This helps identify changes in transaction activity over time and provides a foundation for investigating periods with unusual transaction behavior.

---

## 📈 Dashboard Components

### KPI Cards

#### Total Transactions
Shows the overall number of transactions analyzed.

**Value: 5M**

#### Total Transaction Amount
Shows the total monetary value of transactions.

**Value: 1.79bn**

#### Devices Used
Shows the number of device categories represented in the dataset.

**Value: 4**

---

### Fraud Comparison

The fraud comparison visual separates transactions into:

- False – Non-fraudulent
- True – Fraudulent

This provides a quick understanding of the proportion of fraudulent activity within the complete transaction dataset.

---

### Fraud Transactions by Device Used

This visualization compares fraudulent transactions across different device categories.

**Why this comparison?**

Device-based analysis can help identify whether certain channels of device usage are associated with greater fraud activity.

---

### Fraud by Payment Channel

This visualization compares fraudulent transactions across payment channels.

**Why this comparison?**

Different payment channels may have different transaction behaviors and risk levels. Comparing them helps analysts identify channels that may require closer monitoring.

---

### Transaction Over Time

The time-series visualization shows transaction activity across 2023 and 2024.

**Why this comparison?**

Fraud and transaction activity can change over time. A time-based view helps identify periods of increased activity and potential anomalies.

---

## 🎛️ Interactive Filters

The dashboard includes slicers that allow users to interactively filter the analysis.

Available filters include:

- Timestamp
- Payment Channel
- Device Used
- Transaction Type

These filters allow users to investigate specific subsets of the transaction data without changing the underlying dashboard.

---

## 💡 Key Findings

Based on the dashboard:

- The dataset contains approximately **5 million transactions**.
- The total transaction value is approximately **1.79 billion**.
- Fraudulent transactions account for approximately **3.59%** of all transactions.
- Approximately **96.41%** of transactions are classified as non-fraudulent.
- Fraudulent transactions can be compared across four device categories: ATM, POS, Web and Mobile.
- Fraudulent transactions can also be analyzed across ACH, Card, UPI and Wire Transfer payment channels.
- Transaction activity is analyzed across 2023 and 2024.

---

## 🧠 Why These Comparisons Matter

The dashboard does not simply show the number of fraudulent transactions. It breaks fraud down into different dimensions to make the data more meaningful.

### Fraud vs Non-Fraud

Helps understand the overall fraud proportion.

### Fraud by Device

Helps identify device categories with higher fraud volumes.

### Fraud by Payment Channel

Helps identify potentially high-risk transaction channels.

### Transactions Over Time

Helps identify changes in transaction activity and periods that may require further investigation.

Together, these comparisons provide a more complete picture of financial transaction risk.

---

## 📌 Business Use Case

A financial institution can use a dashboard like this to monitor transaction activity and identify areas requiring further investigation.

For example, analysts could use the dashboard to:

- Monitor fraud volume.
- Compare fraud across payment channels.
- Identify device categories associated with higher fraud activity.
- Track transaction activity over time.
- Filter transactions based on specific transaction characteristics.

The dashboard can therefore act as an initial monitoring and analytical layer for a fraud detection process.

---

## 🚀 Future Improvements

The project can be further enhanced by:

- Creating a dedicated Fraud Rate KPI.
- Adding fraud trends over time separately from total transactions.
- Adding geographic fraud analysis.
- Adding behavioral anomaly analysis.
- Creating drill-through pages for suspicious transactions.
- Adding DAX measures for advanced fraud metrics.
- Implementing predictive machine learning models for fraud prediction.
- Connecting the dashboard to a continuously updated transaction source.

---

## 📚 Skills Demonstrated

- Power BI
- Power Query
- Data Cleaning
- Data Visualization
- Dashboard Development
- KPI Development
- Fraud Analysis
- Interactive Slicers
- Time-Series Analysis
- Business Intelligence
- Data Storytelling

---

## 🖥️ Dashboard Preview

![Financial Fraud Detection Dashboard](Dashboard.png)

---

## 🔍 Conclusion

The Power BI dashboard provides a consolidated view of financial transaction activity and fraud patterns across approximately 5 million transactions.

The analysis shows that **3.59% of transactions are classified as fraudulent**, while **96.41% are non-fraudulent**. This highlights that although fraudulent transactions represent a smaller proportion of overall activity, they still account for a significant volume that requires monitoring.

By analyzing fraud across **devices, payment channels, and time**, the dashboard provides a clearer understanding of where fraudulent activity occurs and how transaction patterns vary across different dimensions.

Overall, the project demonstrates how Power BI can transform large-scale transaction data into an interactive and easy-to-understand dashboard that supports **fraud monitoring, pattern analysis, and data-driven decision-making**.
