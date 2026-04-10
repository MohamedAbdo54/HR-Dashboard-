# 👥 HR Analytics Dashboard | From Data to Clear Decisions

## 📊 Project Overview

This project presents an interactive **HR Analytics Dashboard** built using **Power BI** to analyze employee data and uncover the real story behind **attrition** — not just as a number, but as a complete narrative:
**Who is leaving? Why? And when can we predict it before it happens?**

---

## 🎯 Objective

* Transform raw HR data into **actionable insights**
* Identify and analyze key drivers of attrition, including:

  * Job Level
  * Salary
  * Overtime
  * Satisfaction
  * Growth & Promotion

---

## ⚠️ Challenges

* Large dataset with many **irrelevant columns** affecting performance
* Some metrics were **misleading in representation** (e.g., *PercentSalaryHike*)
* Certain visuals displayed accurate numbers but lacked **clear storytelling**
* Difficulty presenting complex concepts like:

  * Promotion Wait Time
  * Satisfaction vs Attrition
    in a way that is understandable for **non-technical users**

---

## 🛠️ Solutions

### 🧹 Data Cleaning

* Removed non-impactful columns to reduce model size and improve performance

### 📐 Metric Redesign

* Corrected percentage calculations
* Differentiated between **Measures** and **Calculated Columns**

### 📖 Data Storytelling

* Structured the dashboard into multiple pages, each answering a specific question
* Developed custom DAX measures such as:

  * Promotion Wait Time Groups
  * High Performers Attrition %
* Replaced weak visuals with clearer alternatives (e.g., distribution charts instead of scattered values)

---

## 🔍 Key Insights

Attrition does not happen suddenly.
It often begins with:

* **Low satisfaction**
* **High workload (Overtime)**
* **Slow career growth**

This is especially evident among:

* Employees in **lower job levels**
* Employees with **lower salaries**

👉 Therefore, **Satisfaction and Growth** act as strong early indicators of potential attrition.

---

## 🧭 Features

* Interactive dashboard with dynamic filtering
* Drill-down analysis for deeper insights
* Clear and structured data storytelling approach

---

## 🛠 Tech Stack

* **Power BI**
* **DAX (Data Analysis Expressions)**
* **Data Modeling**

---

## 📂 Project Structure

```
📁 HR-Analytics-Dashboard
 ┣ 📁 data
 ┣ 📁 images
 ┣ 📄 HR_Dashboard.pbix
 ┗ 📄 README.md
```

---

## 💡 Future Improvements

* Add **Predictive Analytics (Attrition Forecasting)**
* Integrate **Python / R for advanced analysis**
* Connect to **live HR data sources**

---

## ⭐ Final Note

This project demonstrates how HR data can be transformed into **clear, meaningful insights** that help organizations take proactive decisions and reduce employee attrition.

---
