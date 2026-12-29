# 📊 Data Jobs Dashboard (Power BI)

An interactive two-page **Power BI** dashboard analyzing **479K data job postings** across 2024. Built as **Project #1** while learning core Power BI Desktop workflows, visualization types, interactive slicers, drill-through navigation, and dashboard sharing.

---

## 📸 Dashboard Preview

### 1. Main Overview Dashboard
High-level summary of the data job market, including total job count, average job rating, median yearly/hourly compensation, time-series hiring trends, salary scatter plots, and role-level summary tables with sparklines.

![Data Jobs Dashboard Overview](/images/Project1_Page1.png)

### 2. Job Title Drill-Through Page (Example: Data Analyst)
Detailed role-specific breakdown triggered via the **Drill Through to Job Title** button, featuring salary range gauges, benefit/requirement donut charts, a global job distribution map, hiring platform rankings, and schedule-type treemaps.

![Job Title Drill Through - Data Analyst](/images/Project1_page2.png)

---

## 🔍 Key Insights from the Data

### Market Overview (479K Postings)
* **Median Compensation:** Overall median yearly salary is **$113K** with a median hourly rate of **$47.62/hr**.
* **Most In-Demand Roles:**
  * **Data Engineer:** 128,994 postings (~$126.3K median yearly | $59.16/hr)
  * **Data Analyst:** 112,866 postings (~$90.0K median yearly | $32.50/hr)
  * **Data Scientist:** 97,664 postings (~$125.0K median yearly | $43.03/hr)
* **Highest Paying Roles:** **Senior Data Scientist** ($155.5K median) and **Machine Learning Engineer** ($155.0K median | $60.75/hr) lead in compensation.

### Role Drill-Through Highlights (*Data Analyst*)
* **Salary Range:** $90K median yearly (ranging from $18K to $445K) and $33 median hourly (ranging from $8 to $140).
* **Flexibility & Benefits:** **10%** offer Work From Home, **39%** do not mention a degree requirement, and **15%** list health insurance.
* **Top Hiring Platforms:** Led by **LinkedIn**, **BeBee**, **Indeed**, **ZipRecruiter**, and **Jooble**.
* **Job Schedule Type:** **78%** Full-time, followed by Contractor (6%), Internship, and Part-time roles.

---

## 🛠️ Visualizations & Features Built

Applying the core concepts covered in the course curriculum:

* **Cards & KPIs:** Headline metrics for Job Count, Avg. Job Rating (star visual), Median Yearly Salary, and Median Hourly Salary.
* **Column & Bar Charts:** Ranked job counts across top roles (Page 1) and hiring platform distribution (Page 2).
* **Line Chart & Date Slider:** *Jobs Over Time* trend tracking with an interactive zoom/date slider.
* **Common Charts (Donut, Scatter, & Gauge):**
  * *Hourly vs. Median Salary* scatter plot to compare volume/pay across titles.
  * *Work From Home %, No Degree Mention %, and Health Insurance %* donut charts.
  * Yearly and Hourly salary *Gauge charts*.
* **Map Charts:** *Jobs Globally* bubble map visualizing geographic demand.
* **Uncommon Charts (Treemap):** *Job Schedule Type* hierarchy breakdown.
* **Tables & Sparklines:** *Job Stats* matrix with conditional data bars and in-table *Job Trends* sparklines.
* **Slicers, Buttons & Bookmarks:** Job Title dropdown slicer, conditional **Drill Through to Job Title** button, and a dynamic **Back** button on the drill-through page.

---
### Page 1: High-Level Market View

![Data Jobs Dashboard Page 1](/images/Project1_Page1.png)  

This is your mission control for the data job market. It showcases key KPIs like total job count, median salaries, and top job titles to give you a quick understanding of what's happening in the job market at a glance.

### Page 2: Job Title Drill Through

![Data Jobs Dashboard Page 2](/images/Project1_Page1.png)  

This is the deep-dive page. From the main dashboard, you can drill through to this view to get specific details for a single job title, including salary ranges, work-from-home stats, top hiring platforms, and a global map of job locations.

---

## Conclusion

This dashboard showcases how Power BI can transform raw job posting data into a powerful tool for career analysis. It allows users to slice, filter, and drill through data to make informed decisions about their career paths.

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. Use the **Job Title** slicer on the Overview page to filter the market view.
4. Select any single job title (e.g., *Data Analyst*) in a chart or table, then click **Drill Through to Job Title** to inspect its dedicated breakdown.
5. Click the **Back Arrow** button in the top-left corner to return to the Main Dashboard.

---


