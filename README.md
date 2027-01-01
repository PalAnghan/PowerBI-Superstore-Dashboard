<!-- Animated Header Banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:1E3A8A,100:0284C7&height=220&section=header&text=Superstore%20Sales%20Analytics%20Dashboard&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Interactive%203-Page%20Power%20BI%20Report%20(2014-2017)&descAlignY=58&descSize=17" width="100%" />
</p>

<!-- Animated Typing Subtitle -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=1E3A8A&center=true&vCenter=true&width=760&lines=Sales+%7C+Profit+%7C+Quantity+%7C+Orders+%7C+Profit+Margin;3-Page+Interactive+Power+BI+Dashboard;Power+Query+%E2%80%A2+DAX+Measures+%E2%80%A2+Bookmarks+%E2%80%A2+Custom+Card+UI" alt="Typing SVG" />
</p>

<!-- Tech Badges -->
<p align="center">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/Power_Query-0F172A?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Power Query" />
  <img src="https://img.shields.io/badge/DAX-1E3A8A?style=for-the-badge&logo=databricks&logoColor=white" alt="DAX" />
  <img src="https://img.shields.io/badge/Pages-3_Interactive_Views-0284C7?style=for-the-badge" alt="3 Pages" />
  <img src="https://img.shields.io/badge/PR--1-Red_%26_White-DC2626?style=for-the-badge" alt="PR-1" />
</p>

<!-- Author Quick Links (Top) -->
<p align="center">
  <a href="https://github.com/PalAnghan"><img src="https://img.shields.io/badge/Author-Pal_Anghan-0F172A?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/pal-anghan-7733402b4/"><img src="https://img.shields.io/badge/LinkedIn-Pal_Anghan-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:palanghan8@gmail.com"><img src="https://img.shields.io/badge/Email-palanghan8%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Video Walkthrough](#video-walkthrough)
3. [Dashboard Showcase](#dashboard-showcase)
4. [Key KPIs](#key-kpis)
5. [Dataset Summary](#dataset-summary)
6. [Power Query Data Preparation](#power-query-data-preparation)
7. [DAX Measures](#dax-measures)
8. [Extra Enhancements](#extra-enhancements)
9. [Design Standards](#design-standards)
10. [Key Insights](#key-insights)
11. [Repository Structure](#repository-structure)
12. [How to Run](#how-to-run)
13. [Author](#author)

---

## Project Overview

This repository contains an interactive **3-page Power BI dashboard** (`PR1_Superstore_Analysis.pbix`) built on the **Sample - Superstore** dataset covering **2014 to 2017**. It converts raw retail transaction records into a structured executive reporting system focused on:

* **Executive Monitoring:** Headline KPIs for Sales, Profit, Quantity, Orders, and Profit Margin alongside annual trends and category/segment contribution.
* **Product and Customer Profitability:** Top revenue customers, sub-category sales vs. profit comparison, Top 10 products, and discount-vs.-profit behavior.
* **Regional and Shipping Distribution:** US Filled Map by state, top states ranked by sales, shipping mode share, and city-level profit margins.

---

## Video Walkthrough

<p align="center">
  <a href="PASTE_YOUR_GOOGLE_DRIVE_LINK_HERE">
    <img src="https://img.shields.io/badge/%E2%96%B6%20Watch%20Full%20Dashboard%20Explanation-Google%20Drive-1E3A8A?style=for-the-badge&logo=googledrive&logoColor=white" alt="Watch Video Walkthrough" />
  </a>
</p>

> **Link:** [Open Video Walkthrough on Google Drive](PASTE_YOUR_GOOGLE_DRIVE_LINK_HERE)  
> *(Make sure sharing permission on Google Drive is set to **Anyone with the link can view**.)*

---

## Dashboard Showcase

Each page below pairs its live dashboard screenshot with an exact **Position Map** showing what sits on the top, bottom, left, center, and right of the `1280 × 720` canvas.

### Page 1 - Overview

<p align="center">
  <!-- DRAG AND DROP PAGE 1 (Overview) SCREENSHOT ON THIS LINE IN GITHUB EDIT MODE -->
  <img width="1223" height="696" alt="image" src="https://github.com/user-attachments/assets/879c602d-985d-468c-913c-87be19ea8fbb" />

</p>

| Position on Canvas | Visual / Control | Purpose |
| :--- | :--- | :--- |
| **Top Left** | `Superstore Sales Overview` Title | Clear page header across the top bar |
| **Top Right** | **`Reset Filters` Button** *(Bookmark)* | One-click reset back to default unfiltered view |
| **Row 2 (Full Width)** | **5 KPI Cards** | `Total Sales (2.30M)`, `Total Profit (286.40K)`, `Total Quantity (38K)`, `Total Orders (5K)`, `Profit Margin (12.47%)` |
| **Row 3 Left** | **`Region` Tile Slicer** | Horizontal buttons for `Central`, `East`, `South`, `West` |
| **Row 3 Right** | **`Year` Range Slider** | Dynamic filter spanning `2014` to `2017` |
| **Bottom Left** | **`Sales & Profit Trend`** | Combo chart tracking annual sales and profit trajectory |
| **Bottom Center** | **`Sales by Category`** | Donut chart (`2.30M` center label) split by `Technology`, `Furniture`, and `Office Supplies` |
| **Bottom Right** | **`Sales & Profit by Segment`** | Clustered column chart comparing `Consumer`, `Corporate`, and `Home Office` |

---

### Page 2 - Product and Customer Analysis

<p align="center">
  <!-- DRAG AND DROP PAGE 2 (Product & Customer Analysis) SCREENSHOT ON THIS LINE IN GITHUB EDIT MODE -->
  <img width="1230" height="702" alt="image" src="https://github.com/user-attachments/assets/b8acb496-303a-451c-9cdd-163a9bc173f5" />
</p>

| Position on Canvas | Visual / Control | Purpose |
| :--- | :--- | :--- |
| **Top Left** | `Product & Customer Analysis` Title | Clean page heading aligned with Page 1 |
| **Top Right** | **`Category` Tile Slicer** | Horizontal filter buttons for `Furniture`, `Office Supplies`, `Technology` |
| **Top Row (Full Width)** | **`Top Customers` Matrix** | Lists `Customer Name`, `Total Orders`, `Total Sales`, and `Total Profit` with manually balanced column widths |
| **Bottom Left** | **`Sales & Profit by Sub-Category`** | Horizontal bar chart comparing profit vs. sales across every sub-category |
| **Bottom Center** | **`Top 10 Products by Sales`** | Top-N filtered bar chart ranking the highest-grossing products |
| **Bottom Right** | **`Sales vs. Profit & Discount`** | Bubble/scatter plot analyzing sales, profit, and discount across sub-categories |

---

### Page 3 - Regions and Shipping

<p align="center">
  <!-- DRAG AND DROP PAGE 3 (Regions & Shipping) SCREENSHOT ON THIS LINE IN GITHUB EDIT MODE -->
  <img width="1227" height="697" alt="image" src="https://github.com/user-attachments/assets/2eeb2609-041a-426c-b71f-c9d792018d4d" />

  

</p>

| Position on Canvas | Visual / Control | Purpose |
| :--- | :--- | :--- |
| **Top Left Header** | `Regions & Shipping` Title | Matching page heading across the top |
| **Upper Left (Side-by-Side)** | **`Region` & `Ship Mode` Slicers** | Filter by region and shipping class (`First Class`, `Same Day`, `Second Class`, `Standard Class`) |
| **Bottom Left** | **`Total Sales and Total Profit by State` Map** | Interactive US Filled Map visualizing state-level performance |
| **Top Right** | **`Total Sales by State`** | Horizontal bar chart ranking top-performing states |
| **Middle Right** | **`Total Orders by Ship Mode`** | Donut chart (`5K` center label) showing order volume by shipping class |
| **Bottom Right** | **`City` Performance Matrix** | Displays `City`, `Total Profit`, `Total Sales`, and `Profit Margin` with spread-out columns |

---

## Key KPIs

| Metric | Overall Value | Meaning |
| :--- | :---: | :--- |
| **Total Sales** | `2.30M` | Cumulative gross revenue (`2014-2017`) |
| **Total Profit** | `286.40K` | Net profit after costs and discounts |
| **Total Quantity** | `38K` | Total product units sold |
| **Total Orders** | `5K` | Distinct customer orders processed |
| **Profit Margin** | `12.47%` | Overall profit-to-sales ratio |

---

## Dataset Summary

| Attribute | Details |
| :--- | :--- |
| **File Name** | `Sample - Superstore.csv` (`2.18 MB`) |
| **Time Period** | `2014` to `2017` |
| **Categorical Fields** | `Category`, `Sub-Category`, `Product Name`, `Customer Name`, `Segment`, `Country`, `Region`, `State`, `City`, `Ship Mode` |
| **Date Fields** | `Order Date`, `Ship Date` |
| **Numeric Fields** | `Sales`, `Profit`, `Quantity`, `Discount`, `Order ID` |

---

## Power Query Data Preparation

Before building any visuals, the raw CSV file was prepared in **Power Query**:

* **Data Type Verification:** Enforced proper types across dates (`Order Date`, `Ship Date`), numeric/currency columns (`Sales`, `Profit`, `Discount`, `Quantity`), and text fields.
* **Data Quality Checks:** Audited columns for missing values, stray formatting, and inconsistent records prior to loading.
* **Geographic Roles:** Categorized `Country`, `State`, and `City` fields properly for accurate plotting on the US Filled Map visual.
* **Clean Model Organization:** Loaded a streamlined `Sample - Superstore` table with consistent field naming so slicers and cross-filtering remain responsive.

---

## DAX Measures

Reusable DAX measures power the KPI cards, charts, matrices, and dynamic slicer updates:

```dax
Total Sales = SUM('Sample - Superstore'[Sales])

Total Profit = SUM('Sample - Superstore'[Profit])

Total Quantity = SUM('Sample - Superstore'[Quantity])

Total Orders = DISTINCTCOUNT('Sample - Superstore'[Order ID])

Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
```

* **`Profit Margin`** uses `DIVIDE(..., ..., 0)` so filtering down to individual cities or sparse categories avoids divide-by-zero errors.

---

## Extra Enhancements

Beyond the standard baseline assignment report, the following extra features and UI refinements were implemented:

| Enhancement | Standard Baseline | Extra Work Built in This Project |
| :--- | :--- | :--- |
| **One-Click Filter Reset** | Users uncheck slicers manually | Added a custom-styled **`Reset Filters` button** wired to a **Power BI Bookmark** on Page 1 to restore the full unfiltered view in one click |
| **Precision Grid Alignment** | Freehand mouse placement | Set exact `X`, `Y`, `Width`, and `Height` values (`Format visual -> General -> Properties`) on every visual and title box across all 3 pages |
| **Modern Card UI Borders** | Default borderless white boxes | Applied uniform `1 px` light-gray borders with **`8 px` rounded corners** and matched canvas backgrounds across visuals |
| **Horizontal Tile Slicers** | Vertical checkbox lists | Converted `Region` (Page 1) and `Category` (Page 2) slicers into clean **horizontal Tile buttons** for faster one-click interaction |
| **Manual Column Balancing** | Auto-sized columns bunched on the left | Disabled **`Auto expand`** on both `Top Customers` (Page 2) and `City` (Page 3) matrices and spread columns evenly across the full box width |
| **Top-N Filtering** | Unfiltered long lists | Configured Top-N filters on `Top Customers`, `Top 10 Products by Sales`, and `Total Sales by State` so key drivers stay immediately readable |
| **Pre-Export Cleanliness** | Exporting with active slicers stuck | Cleared active slicers on all 3 pages before generating `PR1_Superstore_Analysis.pdf` alongside the live `.pbix` file |

---

## Design Standards

| Element | Specification |
| :--- | :--- |
| **Canvas Size** | `1280 × 720` (16:9 widescreen) |
| **Theme & Palette** | Dark navy headers and primary bars (`#0F172A` / `#1E3A8A`), accent blues, light neutral canvas |
| **Visual Cards** | `1 px` light-gray border, `8 px` rounded corners |
| **Typography** | Clean `Segoe UI` hierarchy with bold dark navy page titles |
| **Page Tabs** | `Overview`, `Product & Customer Analysis`, `Regions & Shipping` |

---

## Key Insights

* **Growth Trajectory:** Annual sales and profit rise sharply across the later years of the dataset, peaking in **`2017`**.
* **Profitability Balance:** Overall revenue reaches **`2.30M`** with **`286.40K`** net profit (**`12.47%`** overall profit margin), showing how pricing and discounts shape net returns.
* **Customer Segments:** **`Consumer`** leads both sales and profit, followed by **`Corporate`** and **`Home Office`**.
* **Shipping Utilization:** **`Standard Class`** handles the largest share of the **`5K`** total orders, ahead of `Second Class`, `First Class`, and `Same Day`.
* **Sub-Category Spread:** Several high-volume sub-categories drive strong positive profit, while a few discounted sub-categories contribute negative profit worth closer review.

---

## Repository Structure

```text
PowerBI-Superstore-Dashboard/
├── PR1_Superstore_Analysis.pbix    # Interactive 3-page Power BI Desktop file (1.41 MB)
├── PR1_Superstore_Analysis.pdf     # Exported static 3-page PDF report (1.36 MB)
├── Sample - Superstore.csv         # Raw dataset covering 2014-2017 (2.18 MB)
└── README.md                       # Complete project documentation
```

---

## How to Run

1. **Interactive Dashboard (`.pbix`):**
   * Download `PR1_Superstore_Analysis.pbix` from this repository.
   * Open it in **Microsoft Power BI Desktop**.
   * Switch between **`Overview`**, **`Product & Customer Analysis`**, and **`Regions & Shipping`** using the bottom tabs.
   * Filter using the **Region**, **Year**, **Category**, and **Ship Mode** slicers, and click **`Reset Filters`** on Page 1 to return to the full dataset.
2. **Quick Static Preview (`.pdf`):**
   * Open `PR1_Superstore_Analysis.pdf` directly in any browser or PDF viewer to inspect all 3 pages without installing Power BI Desktop.

---

## Author

**Pal Anghan**

<p align="left">
  <a href="https://github.com/PalAnghan"><img src="https://img.shields.io/badge/GitHub-%40PalAnghan-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/pal-anghan-7733402b4/"><img src="https://img.shields.io/badge/LinkedIn-Pal_Anghan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:palanghan8@gmail.com"><img src="https://img.shields.io/badge/Email-palanghan8%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<!-- Animated Footer Wave -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284C7,50:1E3A8A,100:0F172A&height=120&section=footer" width="100%" />
</p>
