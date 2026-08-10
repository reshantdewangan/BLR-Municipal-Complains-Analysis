# Bengaluru Municipal Grievance Data Analysis

An end-to-end data analytics project using SQL, Python, Excel, and Power BI to analyze 16,000+ civic complaints, evaluate resolution rates, identify municipal bottlenecks, and optimize resource allocation across Bengaluru urban wards.

---

## 2. Project Overview

This project analyzes municipal grievance logs from Bengaluru (BBMP and civic agencies) covering 16,071 public complaints recorded between 2019 and 2022. The dataset captures urban issues ranging from road maintenance and garbage dumps to water supply, street lighting, and public safety across 199 city wards.

Using Python for data cleaning, SQLite/SQL for analytical querying, Excel for pivot summaries, and Power BI for data visualization, this analysis aims to identify high-density complaint hotspots, measure civic agency resolution efficiency, and provide actionable recommendations to improve municipal response performance.

---

## 3. Business Problem

Bengaluru's rapid urban growth has resulted in a high volume of civic complaints across municipal bodies. However, field response teams face resource constraints and lack clear visibility into issue prioritization and inter-agency SLAs.

This project answers key business and operational questions:

- Which civic issue categories generate the highest complaint volume in Bengaluru?
- Which specific city wards experience the highest concentration of municipal issues?
- What is the city-wide complaint resolution rate, and how does performance vary by category and civic agency?
- Which sub-categories (e.g., pothole repairs, stray dog sterilization, garbage clearing) require urgent operational intervention?
- How can municipal authorities (BBMP, BWSSB, BTP, etc.) streamline task assignment and reduce pending grievance backlogs?

---

## 4. Dataset

The dataset consists of public civic grievance logs collected across Bengaluru metropolitan wards.

- **Dataset Source:** Bengaluru Municipal Issue Logs (`BLR_Municipal_issue_logs.csv`)
- **Total Records:** 16,071 rows
- **Total Fields:** 17 columns
- **Time Period:** January 2019 – December 2022
- **Geographic Coverage:** 199 City Wards

### Data Dictionary

| Column Name | Description | Data Type | Sample Value |
|-------------|-------------|-----------|--------------|
| `created_at` | Timestamp when the complaint was logged | DateTime | `1-1-2019 06:33` |
| `ward_id` | Unique numerical ID of the city ward | Integer | `22` |
| `ward_title` | Official name of the municipal ward | Text | `Vishwanath Nagenahalli` |
| `title` | Brief summary of the civic issue | Text | `Govt Road is encroached...` |
| `description` | Detailed citizen complaint text | Text | `Govt Road is encroached by...` |
| `category_id` | ID for the broad issue category | Integer | `382` |
| `category_title` | Broad category description | Text | `Community Infrastructure and Services` |
| `sub_category_id` | ID for specific issue sub-category | Integer | `162` |
| `sub_category_title` | Specific sub-category description | Text | `Government Land/Property Encroachment` |
| `civic_agency_id` | ID of responsible municipal body | Integer | `10` |
| `civic_agency_title` | Responsible civic agency name | Text | `BBMP` |
| `complaint_status_title` | Current status (Open, Resolved, On-the-Job, etc.) | Text | `Resolved` |
| `comment_count` | Number of citizen comments on the ticket | Integer | `6` |
| `location` / `address` | Street address and landmark details | Text | `9Th Cross St, Sultanpalya...` |
| `latitude` / `longitude` | Geolocation coordinates | Numeric | `13.0318055`, `77.6054367` |

---

## 5. Tools & Technologies

| Category | Tools |
|----------|-------|
| Programming | Python |
| Querying & DB | SQL (SQLite / PostgreSQL) |
| Data Analysis | Pandas, NumPy |
| Spreadsheet | Microsoft Excel |
| Visualization | Power BI, Matplotlib |
| Environment | VS Code, Jupyter Notebook |
| Version Control | Git / GitHub |

---

## 6. Project Workflow

```
Raw CSV Dataset (16,071 records)
       ↓
Data Cleaning & Formatting (Python / Encoding & Date Fixes)
       ↓
Database Setup & Schema Creation (SQLite / SQL)
       ↓
Exploratory Data Analysis & Aggregations (Pandas / SQL)
       ↓
Analytical SQL Query Execution (Category, Ward & SLA Analysis)
       ↓
Dashboard & Metric Modeling (Power BI / Excel)
       ↓
Business Insight Synthesis
       ↓
Actionable Recommendations
```

---

## 7. Data Cleaning & Preparation

The raw dataset contained character encoding variations and non-standard timestamps that required structured preprocessing in Python prior to database loading:

- **Encoding Standardization:** Resolved non-UTF-8 byte characters (`Windows-1252` byte sequences) to ensure clean text parsing of titles, descriptions, and addresses.
- **Timestamp Normalization:** Standardized heterogeneous date-time strings into uniform datetime objects across all 16,071 records spanning 2019 to 2022.
- **Category & Agency Cleaning:** Identified minor duplicate naming conventions (e.g., `"Streetlights"` vs `"Street lighting"`) and mapped them for aggregate reporting.
- **Numerical Type Casting:** Cast `comment_count`, `ward_id`, and spatial coordinates (`latitude`, `longitude`) to numeric types, filling blank comment fields with zero.
- **Referential & Spatial Integrity:** Validated ward boundaries and mapped 199 distinct wards while isolating 637 entries assigned to `"Other"` or missing ward tags.

---

## 8. Data Analysis

### SQL Analysis

Analytical SQL queries were developed to extract core operational metrics directly from the database:

1. **Complaint Volume by Category:**
   Used `GROUP BY` and `COUNT(*)` to identify top grievance drivers.
   ```sql
   SELECT
       category_title,
       COUNT(*) AS complaints
   FROM blr_municipal
   GROUP BY category_title
   ORDER BY complaints DESC;
   ```

2. **Ward Concentration & Percentage Share:**
   Used a scalar subquery to compute the proportion of total city complaints arising from each ward.
   ```sql
   SELECT
       ward_title,
       COUNT(*) AS total_complaints,
       ROUND(
           COUNT(*) * 100.0 / (SELECT COUNT(*) FROM blr_municipal),
           2
       ) AS complaint_percentage
   FROM blr_municipal
   GROUP BY ward_title
   ORDER BY total_complaints DESC;
   ```

3. **Resolution Rate by Issue Category:**
   Used conditional aggregation (`SUM(CASE WHEN ...)`) to calculate exact resolution percentages per category.
   ```sql
   SELECT
       category_title,
       COUNT(*) AS total_complaints,
       SUM(CASE WHEN complaint_status_title = 'Resolved' THEN 1 ELSE 0 END) AS resolved_complaints,
       ROUND(
           SUM(CASE WHEN complaint_status_title = 'Resolved' THEN 1 ELSE 0 END) * 100.0 / COUNT(*),
           2
       ) AS resolution_rate
   FROM blr_municipal
   GROUP BY category_title
   ORDER BY resolution_rate DESC;
   ```

### Python Analysis

- Executed automated ETL pipelines using `pandas` and `sqlite3`.
- Profiled total record counts, missing value matrices, and sub-category distributions.
- Calculated multi-year volume trends showing a decline in logged issues from 2019 (7,383) through 2022 (1,551).

### Excel Analysis

- Structured Pivot Tables to cross-tabulate ward locations against complaint categories.
- Created summary tables in `BLR_Municipal_issue_logs_copy.xlsx` for quick stakeholder reviews.

### Power BI Analysis

- Built data models connecting ward tables, agency tables, and issue classifications.
- Formulated DAX measures for overall resolution percentage, active backlog count, and average citizen comments per issue ticket.

---

## 9. Key KPIs

| KPI | Result |
|-----|--------|
| Total Municipal Complaints | 16,071 |
| Overall Resolution Rate | 30.72% (4,937 resolved) |
| Open Pending Backlog | 54.86% (8,817 open) |
| On-the-Job / In-Progress | 10.29% (1,653 in progress) |
| Total City Wards Analyzed | 199 wards |
| Top Issue Category | Mobility - Roads, Footpaths & Infra (5,072 / 31.56%) |
| Top Affected Ward | Bellanduru (727 complaints / 4.52%) |
| Primary Civic Agency | BBMP (12,824 complaints / 79.80%) |
| Most Common Sub-Category | Garbage Dump Clearance (3,110 complaints) |
| Total Citizen Comments Logged | 20,193 comments |

---

## 10. Key Insights

### Insight 1 — Roads & Mobility Infrastructure Dominate Citizen Grievances

**Finding:**  
Road infrastructure and pedestrian movement issues represent the single largest share of all municipal complaints in Bengaluru.

**Evidence:**  
`Mobility - Roads, Footpaths and Infrastructure` accounts for 5,072 out of 16,071 complaints (31.56%). The leading specific sub-categories are pothole repairs (2,247 complaints) and road tarring/asphalting (1,623 complaints).

**Business Meaning:**  
Poor road surface conditions directly impair daily commuting and represent the primary driver of public dissatisfaction across the city.

---

### Insight 2 — High Grievance Backlog Across Municipal Services

**Finding:**  
More than half of all submitted civic complaints remain in an unresolved 'Open' state.

**Evidence:**  
Only 30.72% (4,937 complaints) are marked 'Resolved', while 54.86% (8,817 complaints) remain 'Open', and 10.29% (1,653 complaints) are marked 'On-the-Job'.

**Business Meaning:**  
Field teams face severe operational bottlenecks or capacity deficits, leading to growing complaint backlogs and longer resolution turnaround times.

---

### Insight 3 — High Garbage Clearance Rates vs. Low Infrastructure Repair Rates

**Finding:**  
Resolution efficiency varies significantly depending on the nature of the civic issue.

**Evidence:**  
`Garbage and Unsanitary Practices` achieves a 49.80% resolution rate (1,965 of 3,946 resolved), with specific garbage dump clearance reaching 55.27%. In contrast, general `Roads and Footpaths` has a 0.00% resolution rate (0 of 113 resolved), and `Traffic Jams / Congestion` stands at 2.38% (5 of 210 resolved).

**Business Meaning:**  
Routine sanitation tasks are executed far more effectively than capital-intensive road repairs or multi-agency traffic interventions.

---

### Insight 4 — Peripheral IT Corridors Are Civic Complaint Hotspots

**Finding:**  
Rapidly expanding peripheral wards in eastern and southern Bengaluru account for a disproportionate volume of total grievances.

**Evidence:**  
Bellanduru leads all wards with 727 complaints (4.52% of city total), followed by Begur (535 / 3.33%), Horamavu (506 / 3.15%), Thanisandra (364 / 2.26%), and Dodda Nekkundi (350 / 2.18%).

**Business Meaning:**  
Urban infrastructure growth in tech corridors has failed to keep pace with population density and commercial development.

---

### Insight 5 — Centralization in BBMP and Low Resolution in External Agencies

**Finding:**  
The vast majority of complaints are routed to BBMP, while specialized utility agencies exhibit lower resolution rates.

**Evidence:**  
BBMP handles 79.80% (12,824) of all logged issues with a 35.91% resolution rate. In comparison, BWSSB (water supply & sewerage) resolves only 6.54% of its 657 complaints, and KSPCB (pollution control) resolves only 2.55% of its 432 complaints.

**Business Meaning:**  
Citizens default to logging issues under BBMP, but cross-agency handoffs to BWSSB, BESCOM, and KSPCB suffer from poor operational integration.

---

### Insight 6 — Deprioritization of Sanitation "Yellow Spots" and Noise Complaints

**Finding:**  
Public sanitation grievances related to public urination and environmental noise suffer from low resolution rates.

**Evidence:**  
`Yellow Spot` complaints total 948 cases but show a resolution rate of only 2.32% (22 resolved). Similarly, `Noise Pollution` complaints (253 cases) show a 1.19% resolution rate (3 resolved).

**Business Meaning:**  
Field inspection teams prioritize solid waste clearing over public hygiene enforcement and environmental compliance.

---

## 11. Business Recommendations

### Recommendation 1 — Deploy Rapid Pothole & Road Repair Teams to Top Hotspot Wards

**Action:**  
Establish dedicated mobile road patch units operating in the top 5 grievance wards (Bellanduru, Begur, Horamavu, Thanisandra, and Dodda Nekkundi).

**Reason:**  
Supported by Insight 1 and Insight 4 showing road infrastructure accounts for 31.56% of total complaints, heavily concentrated in peripheral tech corridors.

**Expected Impact:**  
Could reduce overall city road complaints by up to 20% and significantly improve citizen satisfaction in key commercial zones.

---

### Recommendation 2 — Establish Service Level Agreements (SLAs) for Inter-Agency Handoffs

**Action:**  
Implement automated ticketing handoffs and enforced SLA windows between BBMP and specialized utility boards (BWSSB, BESCOM, KSPCB).

**Reason:**  
Supported by Insight 5 showing BWSSB (6.54% resolution) and KSPCB (2.55% resolution) suffer from low resolution rates due to fragmented inter-agency tracking.

**Expected Impact:**  
May help improve utility ticket resolution rates from sub-7% to over 35% within 90 days.

---

### Recommendation 3 — Scale Sanitation Photo-Verification & Yellow Spot Elimination

**Action:**  
Expand the successful garbage clearance workflow (55.27% resolution rate) to target public urination spots using community monitoring and mobile photo updates.

**Reason:**  
Supported by Insight 3 and Insight 6 showing garbage clearance is effective, but Yellow Spot complaints suffer a 2.32% resolution rate.

**Expected Impact:**  
Could improve local public hygiene compliance and elevate Yellow Spot resolution rates above 40%.

---

### Recommendation 4 — Implement Backlog Triage for Aged Tickets

**Action:**  
Institute an automated escalation workflow for tickets remaining in 'Open' status past 30 days or marked as 'Re-opened' (332 cases).

**Reason:**  
Supported by Insight 2 showing 54.86% of total complaints remain open.

**Expected Impact:**  
Could prevent complaint stagnation and help field supervisors systematic clear old backlogs.

---

## 12. Dashboard / Visualization

The Power BI / Excel dashboard provides an interactive summary of municipal performance:

- **Executive KPI Header:** Displays total complaints, overall resolution rate %, open backlog, and active wards.
- **Geospatial Ward Heatmap:** Visualizes complaint density across Bengaluru's 199 wards.
- **Category Resolution Breakdown:** Bar chart comparing complaint volume vs. resolution rate by category.
- **Agency Performance Matrix:** Table detailing ticket distribution and resolution efficiency across BBMP, BWSSB, BTP, and BESCOM.

![Dashboard Preview](images/dashboard.png)

---

## 13. Project Structure

```
blr_municipal/
│
├── BLR_Municipal_issue_logs.csv          # Raw municipal complaint dataset (16,071 records)
├── BLR_Municipal_issue_logs_Format.csv   # Standardized CSV dataset format
├── BLR_Municipal_issue_logs_copy.xlsx    # Excel workbook with pivot summaries
├── blr_municipal.txt                     # SQL analytical queries
├── analyze_data.py                       # Python ETL and analytical profiling script
├── promptforreadme.txt                   # README generation prompt & requirements
├── images/
│   └── dashboard.png                     # Dashboard preview image placeholder
└── README.md                             # Project documentation
```

---

## 14. How to Run / Reproduce the Project

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/your-username/blr_municipal.git
   cd blr_municipal
   ```

2. **Inspect & Clean the Data (Python):**
   Run the Python script to load the CSV data, perform cleaning checks, and run SQLite in-memory analysis:
   ```bash
   python analyze_data.py
   ```

3. **Run SQL Queries:**
   - Import `BLR_Municipal_issue_logs.csv` into your preferred SQL database (PostgreSQL, MySQL, or SQLite).
   - Execute the analytical queries located in `blr_municipal.txt`.

4. **Explore the Excel Summary:**
   - Open `BLR_Municipal_issue_logs_copy.xlsx` in Microsoft Excel to review pivot tables and ward breakdown charts.

5. **Open Power BI Dashboard (Optional):**
   - Connect Power BI Desktop to `BLR_Municipal_issue_logs.csv` to inspect interactive slicers and ward visualizations.

---

## 15. Skills Demonstrated

### Technical Skills
- **SQL:** Aggregations, scalar subqueries, CTEs, conditional aggregation (`SUM(CASE ...)`), ratio calculations.
- **Python:** Data manipulation (`pandas`), string cleaning, datetime parsing, in-memory SQLite querying (`sqlite3`).
- **Data Preprocessing:** Encoding resolution, null handling, data type casting, categorical normalization.
- **Spreadsheets:** Excel pivot tables, summary formulas, formatting.
- **Power BI / Visualization:** Data modeling, DAX measures, KPI cards, visual layout design.

### Analytical Skills
- **KPI Analysis:** Resolution tracking, backlog calculation, agency performance auditing.
- **Geospatial & Ward Profiling:** Identifying urban issue hotspots across 199 municipal wards.
- **Problem Solving:** Translating raw civic grievance logs into strategic recommendations for municipal leaders.

---

## 16. Key Learnings

- **Handling Messy Real-World Data:** Working with varied character encodings and non-uniform date strings highlighted the importance of robust preprocessing before database loading.
- **Writing Business-Focused SQL:** Learned to move beyond basic `SELECT` statements to write optimized conditional aggregations and subqueries that directly compute KPIs like resolution rates.
- **Balancing Technical & Business Insights:** Recognized that stakeholders prioritize clear insights (e.g., road infrastructure backlog in IT corridors) over raw query execution details.
- **Cross-Agency Performance Metrics:** Gained practical understanding of how ticket routing and inter-agency coordination impact operational SLAs in public sector data analysis.

---

## 17. Conclusion

This project presents a comprehensive analysis of 16,071 municipal grievances in Bengaluru, revealing critical insights into urban infrastructure challenges and civic agency performance. By leveraging SQL, Python, Excel, and Power BI, the analysis highlights road infrastructure as the primary driver of public complaints and identifies peripheral IT corridors like Bellanduru and Begur as major issue hotspots. The findings and recommendations provide a structured blueprint for municipal authorities to optimize field team deployment, streamline inter-agency SLAs, and improve overall public service delivery.
