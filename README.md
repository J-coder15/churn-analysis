# churn-analysis
# 📊 Customer Churn Analysis (Power BI)

## 📌 Project Overview

This project analyzes customer churn patterns using a telecommunications dataset. The dataset consists of **two related tables** containing customer information, usage behavior, and service plan details.

The goal of this analysis is to identify patterns that influence **customer dissatisfaction and churn**, particularly focusing on **service usage, voicemail plans, customer service calls, and regional differences**.

Power BI was used to perform the data modeling, visualization, and insights generation.

---

# 📂 Dataset Structure

### Table 1: Customer Information

Contains customer demographic and account-related details.

**Key Columns**

* Customer ID
* State
* Area Code
* Account Length
* Customer Service Calls
* Churn Status

### Table 2: Service Usage

Contains information about how customers use the telecom services.

**Key Columns**

* Total Day Calls
* Total Evening Calls
* Total Night Calls
* International Calls
* Voice Mail Plan
* Number of Voice Mail Messages

---

# 📈 Key Analysis & Insights

## 🗽 New York Customer Insights

* The **average account length** in New York is **120.73 days**, showing that many customers maintain relatively long service periods.
* Customers made an **average of 1.80 customer service calls**, suggesting moderate support interaction.
* The **total number of day calls** recorded is approximately **7,000 calls**.
* The **average number of total day calls per customer** is **94.00**.

### ⚠️ Customer Dissatisfaction

* Over **4,000 customers in New York** were identified through their **Customer IDs** as being dissatisfied with the service.
* This indicates a **significant churn risk** within the region and suggests the need for improvements in customer experience and service delivery.

---

# ☎️ Voice Mail Plan Analysis

* All customers analyzed were **subscribed to a voice mail plan**.
* **27 customers sent 27 voice mail messages**, indicating a **seamless usage of the voicemail service** among subscribers.

---

# 📍 Area Code Voice Mail Distribution

Three area codes were analyzed for voicemail usage:

| Area Code | Percentage of Voice Mail Messages |
| --------- | --------------------------------- |
| 415       | **57.47%** (Highest)              |
| 408       | **25.93%**                        |
| 510       | **16.6%** (Lowest)                |

🔎 **Insight:**
Area code **415 dominates voicemail activity**, suggesting higher engagement with voicemail services compared to other regions.

---

# 📊 Customer Usage Behavior

A **table visualization** was created to better understand how customers interact with the telecom services. The table displays:

* Customer ID
* State
* Day Calls
* Evening Calls
* Night Calls
* International Calls

This visualization allows for a **detailed breakdown of service usage across different times of the day**, helping to identify patterns that may contribute to customer churn.

---

# 🛠 Tools Used

* **Power BI** – Data visualization and dashboard creation
* **Power Query** – Data cleaning and transformation
* **Data Modeling** – Relationship creation between tables

---

# 🎯 Conclusion

The analysis highlights that **customer dissatisfaction in New York is significant**, with thousands of customers potentially at risk of churn.

Key factors influencing customer behavior include:

* Frequency of **customer service calls**
* **Usage patterns** across day, evening, and night
* **Voice mail plan adoption**
* **Regional differences** in service engagement

Understanding these patterns can help telecom companies **improve service quality, reduce churn, and enhance customer retention strategies**.


