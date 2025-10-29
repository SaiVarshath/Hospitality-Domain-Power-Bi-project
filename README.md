# 🏨 End-to-End Data Analytics Project: Hospitality Revenue Insights (Power BI)

This repository contains the data and process for an end-to-end data analytics project focused on the hospitality domain, where a comprehensive dashboard is built in Power BI to generate key revenue insights for a hotel chain.


***

## ✨ Project Goal & Overview

The objective is to act as a Data Analyst for "Atliq Grands" (a fictional 5-star hotel chain) to provide management with deep insights into their revenue and operational performance. The dashboard is designed to facilitate a **Level 1** to **Level 2** analysis, moving from high-level KPIs to deep dives into specific cities, properties, and booking channels.

### Key Focus Areas:
* **Data Modeling:** Implementing a **Star Schema** to efficiently connect Fact (Bookings, Aggregated Bookings) and Dimension (Hotels, Dates, Rooms) tables.
* **Metric Creation:** Defining critical hospitality KPIs using **DAX**.
* **Decision Making:** Identifying business opportunities, such as the need for dynamic pricing strategies, by analyzing data trends.

***

## 📊 Key Hospitality Metrics & Concepts

This project centers around the core metrics used by Revenue Managers in the hotel industry:

| Metric | Formula/Concept | Business Insight |
| :--- | :--- | :--- |
| **RevPar (Revenue Per Available Room)** | Total Revenue / Total Sellable Room Nights (SRN) | The ultimate indicator of a property's revenue generation capability. |
| **ADR (Average Daily Rate)** | Total Revenue / Total Rooms Sold | The average realized price per room. |
| **Occupancy %** | Successful Bookings / Total Capacity | The percentage of rooms sold over total available capacity. |
| **Realization %** | Utilized Room Nights (URN) / Booked Room Nights (BRN) | Measures the percentage of bookings that actually result in a stay, factoring in **Cancellations** and **No Shows**. |
| **DSRN (Daily Sellable Room Nights)** | Total number of rooms physically available to sell on a given day. | Helps manage inventory and accounts for rooms that are "Out of Order." |

***

## 🛠️ Technology Stack & Project Flow

| Phase | Tool/Technology | Description |
| :--- | :--- | :--- |
| **Data Source** | CSV/Excel Files | Raw data simulating real-world booking, capacity, hotel, and date information. |
| **Data Transformation** | **Power Query** | Used to clean data, promote headers, and derive new data (e.g., separating `Weekend` from `Weekday`). |
| **Data Modeling** | **Power BI Model View** | Establishing `One-to-Many` relationships between Fact and Dimension tables (Star Schema) using Primary and Foreign Keys (e.g., `Property ID`, `Check-in Date`). |
| **Metric Calculation** | **DAX (Data Analysis Expressions)** | Creating explicit measures and calculated columns (e.g., **RevPar**, **Realization %**, custom **Day Type** logic). |
| **Visualization** | **Power BI** | Building the dashboard, including table formatting, conditional formatting (Data Bars), and creating interactive **Tooltips** to show weekly trends on KPIs. |

***

## 💡 Key Business Insights

During the stakeholder review, the dashboard immediately provided actionable insights:

* **Pricing Opportunity:** The constant **ADR** over several weeks, despite fluctuating occupancy, suggested the hotel was using a **flat pricing strategy**. This highlights a huge opportunity to implement **dynamic pricing** or at least a **weekday vs. weekend** differential pricing to maximize revenue during peak seasons.
* **Impact of Rating:** By sorting properties by the lowest **Occupancy**, a strong correlation was found with the lowest **Average Rating** (e.g., **2.3**). This clearly indicates a service/quality issue, where low ratings are directly contributing to low demand and high cancellation rates.
* **Channel Pricing:** Analysis of ADR by booking platform (Channel) revealed that the hotel was not leveraging promotional strategies (like discounts at checkout) to incentivize direct bookings, even though their direct channels generally offer the highest profit margin.

***

## 💻 Setup and Challenge

To replicate this project and participate in the challenge:

1.  **Download Data:** Access the raw CSV files from the video description.
2.  **Follow the Tutorial:** Complete the Data Transformation, Modeling, and DAX creation steps outlined in the video (or use the provided intermediate Power BI files).
3.  **Final Dashboard Challenge:** Finish the dashboard design, apply unique formatting, and add at least two new visuals/metrics to further enhance the insights for the stakeholder.
