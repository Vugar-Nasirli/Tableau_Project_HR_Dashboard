# HR Analytics Dashboard Project

This project involves the end-to-end implementation of a professional **Human Resources Dashboard** in **Tableau**, designed to provide HR managers with high-level summary insights and a detailed view of employee records.

![HR_Dashboard](img/HR_Dashboard.gif)

HR Dashboard: [Dashboard](/HR_Dashboard.twbx)

HR Dashboard in Tableau Public: [Dashboard](https://public.tableau.com/app/profile/vugar.nasirli/viz/HR_Dashboard_17744542304490/HRDashboard)

## Project Overview
The goal is to analyze human resources data to track key metrics such as employee growth, demographics, performance, and salary distributions. The project features two main views:
1. **Summary View:** Divided into Overview, Demographics, and Income Analysis.

![Summary](/img/P1.png)

![Containers](/img/P1.1.png)

2. **Employee Records View:** A detailed, filterable list of all employees.

![Details](/img/P2.png)

![Containers](/img/P2.1.png)

## Step-by-Step Implementation

### 1. Data Generation and Preparation
- **Data Sourcing:** Since suitable HR datasets were unavailable, a custom dataset was generated using **Python (Faker library)** and **ChatGPT**.
- **Data Connection:** The CSV data was connected to Tableau, ensuring the separator was set to semicolon and encoding to **UTF-8**.
- **Quality Check:** Verified data types for all fields, ensuring geographic roles (City, State) and dates (Birth, Hire, Termination) were correctly mapped.
- **Hierarchies:** Created a hierarchy for **Department > Job Title** to enable easy drill-down analysis.

### 2. Calculated Fields
Several calculated fields were created to drive the dashboard's logic:
- **Status Logic:** Used `IF ISNULL([Termination Date])` to distinguish between **Active** and **Terminated** employees.
- **Total Measures:** Built measures for **Total Hired** (count of IDs), **Total Active**, and **Total Terminated**.
- **Age Groups:** Calculated age using `DATEDIFF` from the birth date and grouped them into brackets (e.g., <25, 25–34, etc.).
- **Length of Hire:** Calculated the duration of employment in years for both active and terminated staff.

### 3. Visualizations
- **Overview Section:** Used **BANs (Big Angry Numbers)** for key KPIs, **line and area charts** for hiring trends over time, **bar charts** for department rankings, and a **geographic map** for city/state distribution.
- **Demographics:** Developed a **pie chart** for gender ratio and **heat maps** to show correlations between age, education, and performance.
- **Income Analysis:** Implemented **Lollipop (Purple) charts** to visualize the salary gap between genders across education levels and a **scatter plot** to correlate age with salary by department.

### 4. Dashboard Design and Interactivity
- **Layout Planning:** Sketched mockups in **Draw.io** to plan a complex container structure (horizontal and vertical) for approximately 15 charts.
- **UI/UX Enhancements:** Designed a custom **Dark Theme** with a specific color palette (Persian Green, Royal Fuchsia, and Grays). **Figma** was used to create a professional background image with lighting effects and rounded edges.
- **Interactivity:**
  - **Action Filters:** Clicking on charts filters the entire dashboard.
  - **Show/Hide Filters:** A dedicated button was created to toggle a floating filter menu, saving space.
  - **Viz-in-Tooltip:** Embedded charts inside tooltips to show job title rankings when hovering over a department.

---

## Business Insights

When presenting this project in a job application, you can highlight these specific data-driven findings:

- **Workforce Trends:** The data shows a total of **8,950 hired employees**, with **966 terminations**. Tracking hiring vs. termination trends over time allows HR to identify periods of high turnover.
- **Gender Pay Gap Analysis:** A significant insight revealed that while male and female salaries are relatively equal for those with High School diplomas, a notable **gap exists for Bachelor's degree holders**, where males earn more. Conversely, **female PhD holders earn approximately 25% more** on average than their male counterparts.
- **Performance Drivers:** Heat map analysis suggests a correlation between education and performance. For example, **48% of PhD holders have "Excellent" ratings**, whereas **34% of High School graduates fall into the "Needs Improvement"** category.
- **Salary Extremes:** The scatter plot identified that **Finance Managers** earn the highest average salaries and tend to be older, while **HR Managers** are the youngest group to reach high-salary brackets.
- **Geographic Concentration:** The HQ in **New York** holds significantly more employees than any other branch, though the map visualization highlights key growth clusters in other states.

## Tools Used
- **Tableau Public:** Visualization and Dashboarding.
- **Python (Faker):** Synthetic Data Generation.
- **Draw.io:** Container and Layout Planning.
- **Figma:** Custom UI and Background Design.