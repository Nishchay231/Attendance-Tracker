# 📊 Automated Employee Attendance Tracker & Payroll Dashboard

An end-to-end **Automated Attendance Tracking and Payroll Reporting System** built using **Microsoft Excel** and **Power BI**. Designed for HR teams, operations managers, and MIS executives, this solution transforms raw daily attendance logs into an interactive, executive-ready dashboard that tracks employee attendance, performance benchmarks, and salary deductions across all 12 months.

---

## 🎯 Project Objective

Manual attendance tracking and payroll reconciliation are time-consuming and prone to human error. The goal of this project is to:
- **Automate** the consolidation of monthly attendance sheets into an annual report.
- **Visualize** employee-level and month-over-month attendance trends (Present, Leave, Absent, and Week Off).
- **Calculate** accurate paid days, per-day salary, absenteeism deductions, and net payable salary dynamically.
- **Evaluate** employee attendance performance against a set organizational benchmark ($85\%$).

---

## 🛠️ Tech Stack & Tools Used

- **Microsoft Excel (`Attendance sheet.xlsx` & `Year Report.xlsx`):** Raw data entry, monthly attendance logs (January–December), automated summary formulas, and payroll structuring.
- **Power Query (ETL):** Data cleaning, unpivoting/transforming monthly sheets, and appending 12 months of attendance records into a unified data model.
- **Power BI Desktop:** Interactive dashboard design, data modeling, and custom visual formatting.
- **DAX (Data Analysis Expressions):** Dynamic measures for Total Paid Days, Salary Deductions, Net Salary, and Performance Score.

---

## 📂 Data Architecture

The project is powered by two structured Excel workbooks:
1. **`Attendance sheet.xlsx`**: Contains granular, month-by-month daily attendance logs (January to December) tracking statuses such as **Present**, **Leave**, **Absent**, and **Week Off** for each Employee ID.
2. **`Year Report.xlsx`**: Acts as the consolidated annual summary table linking employee master details (Employee ID, Employee Name, Base Salary) with aggregated yearly attendance metrics and payroll calculations.

---

## 📈 Dashboard Overview & Features

The Power BI dashboard (`Employee Attendance Tracker`) is designed with a high-contrast dark theme for readability and includes the following interactive components:

### 1. Interactive Slicers & Filters
- **Month Slicer (Left Panel):** One-click filtering across all 12 months (January–December) for granular monthly reviews.
- **Employee ID Dropdown:** Quickly isolate individual employee records (e.g., Employee ID `1001` – *Aaarvi Khaan*).

### 2. Executive KPI Cards
- **Employee Details:** Displays Employee Name and Per Day Salary (e.g., `1.23K`).
- **Attendance Breakdown:** Tracks **Total Days** (`365`), **Total Paid Days** (`341`), **Total Present Days** (`270.00`), **Total Leave Taken** (`19`), **Total Absent Days** (`24`), and **Week Off** (`4` median/month).

### 3. Performance Gauge Chart
- Measures overall attendance consistency on a scale of `0.00` to `1.00`.
- Features a **Target Benchmark Line at `0.85` ($85\%$)** to immediately highlight whether an employee meets company attendance standards (e.g., `0.86` indicates above-target performance).

### 4. Salary Breakdown (Funnel Chart)
- Provides complete payroll transparency by breaking down:
  - **Base Salary:** `450K` ($100\%$)
  - **Deduction (Absenteeism):** `29K`
  - **Total Payable Salary:** `420K` ($93.5\%$ of base salary)

### 5. Monthly Attendance Trend (Clustered Column & Line Combo Chart)
- **Columns:** Compares monthly sums of **Present** (Yellow), **Leave** (Maroon), and **Absent** (Orange) days from January to December.
- **Line (Secondary Axis):** Plots the **Median of Week Off** (Purple) per month (ranging between 4 and 5 days).

---

## 💡 Sample Insights (Employee ID: 1001 – Aaarvi Khaan)

- **Attendance Rate:** Achieved a **0.86 Performance Score**, surpassing the `0.85` organizational target.
- **Paid vs. Unpaid Days:** Out of `365` calendar days, the employee earned `341` paid days (`270` Present + `19` Approved Leaves + `52` Week Offs) with `24` unpaid absent days.
- **Payroll Impact:** Absenteeism resulted in a `29K` salary deduction ($6.5\%$ of the `450K` base salary), yielding a net annual payout of `420K`.
- **Seasonal Trend:** Peak absenteeism occurred in **December** (`5` absent days) and **January** (`4` absent days), while **February, March, May, and November** recorded zero unexcused absences.

---
