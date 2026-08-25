# 📊 Call Center Performance Analysis | Power BI

## 📌 Project Overview

This project analyzes **call center performance and customer service operations** using Microsoft Power BI.

The dashboard transforms raw call center data into interactive business insights covering **call volume, customer satisfaction, agent performance, resolution rates, and response efficiency**.

The objective is to help management identify operational trends, evaluate agent performance, and understand areas that require improvement.

---

## 🎯 Business Objectives

The dashboard was developed to answer key business questions such as:

* How many calls are being handled?
* What percentage of calls are resolved?
* How satisfied are customers?
* Which agents are performing best?
* How does call volume change over time?
* What are the major patterns in call center performance?
* Where are operational improvements required?

---

## 🛠️ Tools & Technologies

* **Power BI** – Dashboard development and visualization
* **Power Query** – Data cleaning and transformation
* **DAX** – Measures and calculated metrics
* **Microsoft Excel / CSV** – Data source
* **Data Modeling** – Relationships and analytical model

---

## 📂 Dataset

The project uses a call center dataset containing information related to calls, agents, customer interactions, resolution status, and satisfaction.

### Key Data Fields

| Category             | Examples                     |
| -------------------- | ---------------------------- |
| Call Information     | Call ID, Date, Time          |
| Agent Information    | Agent Name / Agent ID        |
| Customer Information | Customer-related attributes  |
| Call Outcome         | Resolved, Unresolved         |
| Satisfaction         | Customer satisfaction rating |
| Performance          | Response / handling metrics  |

> **Note:** If the dataset is publicly available, add the original dataset source here.

## 📊 Dashboard

The Power BI dashboard provides an interactive view of call center performance.

### Key KPIs

The dashboard tracks important performance indicators including:

* **Total Calls**
* **Resolved Calls**
* **Unresolved Calls**
* **Resolution Rate**
* **Customer Satisfaction**
* **Average Call / Response Metrics**
* **Agent Performance**

---

## 📈 Dashboard Analysis

### 1. Overall Performance

Provides a high-level overview of call center operations through KPI cards and summary visualizations.

Users can quickly understand:

* Overall call volume
* Resolution performance
* Customer satisfaction
* Operational efficiency

### 2. Agent Performance

Analyzes individual agent performance to identify:

* High-performing agents
* Agents requiring improvement
* Resolution performance
* Customer satisfaction patterns

### 3. Call Trends & Insights

Analyzes call activity over time and helps identify:

* Changes in call volume
* Performance trends
* Peak periods
* Resolution patterns
* Customer satisfaction trends

---

## 🔄 Data Preparation

The dataset was prepared using **Power Query**.

The data preparation process included:

1. Importing the raw dataset
2. Inspecting data types
3. Handling missing values
4. Removing unnecessary fields
5. Cleaning categorical values
6. Standardizing column names
7. Converting columns to appropriate data types
8. Creating required calculated fields
9. Loading the cleaned data into the Power BI model

---

## 🧮 DAX & Calculations

DAX measures were created to calculate important business metrics such as:

* Total Calls
* Resolved Calls
* Unresolved Calls
* Resolution Rate
* Average Satisfaction
* Agent-level performance metrics

Example:

```DAX
Total Calls = COUNTROWS(CallData)
```

Example resolution-rate calculation:

```DAX
Resolution Rate =
DIVIDE(
    [Resolved Calls],
    [Total Calls],
    0
)
```

> Replace these examples with the exact DAX measures used in your `.pbix` file if the column/table names differ.

---

## 🔍 Key Business Insights

The dashboard enables management to identify:

* Overall call center workload
* Resolution effectiveness
* Customer satisfaction patterns
* Differences in agent performance
* Operational trends over time
* Areas where service quality can be improved

The exact insights should be updated based on the final dashboard results rather than making assumptions from the dataset.

---

## 📷 Dashboard Preview
<img width="1413" height="746" alt="Screenshot 2026-08-25 155752" src="https://github.com/user-attachments/assets/81f9aae2-59b3-47b4-ace4-71019f01f644" />
<img width="1412" height="743" alt="Screenshot 2026-08-25 155814" src="https://github.com/user-attachments/assets/e133824a-3a79-4413-a509-9e52ac44873d" />
<img width="1381" height="732" alt="Screenshot 2026-08-25 155829" src="https://github.com/user-attachments/assets/56e12e09-eb98-47c6-856d-ce39685878b1" />

## 📁 Repository Structure

Call-Center-Analytics-PowerBI/
│
├── README.md
│
├── Call_centre_Dashboard.pbix
│
├── Dataset/
│   └── call_center_data.csv
│
├── Screenshots/
│   └── dashboard.png
│
└── Documentation/
    └── data_dictionary.md

## 🚀 How to Use

1. Clone or download this repository.
2. Open `Call_centre_Dashboard.pbix` using Microsoft Power BI Desktop.
3. If required, update the dataset source path.
4. Refresh the data model.
5. Explore the interactive dashboard using filters and visualizations.

---

## 💡 Skills Demonstrated

This project demonstrates practical experience in:

* Data Cleaning
* Data Transformation
* Data Modeling
* DAX
* KPI Development
* Business Intelligence
* Interactive Dashboard Design
* Data Visualization
* Business Analysis
* Power BI

---

## 👩‍💻 Author

**Siva Charitha Reddy**

Aspiring Data Analyst | Power BI | SQL | Excel | Python

LinkedIn: sivacharithareddy-bana-39916a297

GitHub: https://github.com/SivaCharithaReddy

## ⭐ If You Found This Project Useful

Feel free to explore the repository, review the dashboard, and connect with me on LinkedIn.
