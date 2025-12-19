# New York City Airbnb Market Analysis

**A data-driven investigation into NYC's short-term rental market, utilizing advanced SQL to uncover pricing strategies, host performance metrics, and neighborhood trends.**

---

## 📊 Executive Summary
This project analyzes New York City Airbnb data to answer critical business questions for hosts and investors. By processing over 80,000 listings, the analysis identifies the distinct advantages of "Superhosts," quantifies the relationship between price and guest satisfaction, and provides granular neighborhood-level pricing benchmarks.

**Key Findings:**
*   **The "Superhost" Edge:** Superhosts command a **31% higher instant booking rate** and maintain significantly higher response rates (81% vs. 53%), proving that operational responsiveness is a key differentiator.
*   **Price vs. Quality:** Surprisingly, there is a **weak to negligible correlation** between higher prices and higher review scores, suggesting that luxury listings do not automatically guarantee superior guest experiences.
*   **Cleanliness is King:** Use of "Hotel rooms" and "Shared rooms" showed the highest variance in cleanliness ratings, identifying a critical area for improvement for non-Superhosts competing in these categories.

## 🛠️ Technical Implementation (SQL)
This project demonstrates **advanced SQL capabilities** used to transform raw, messy data into actionable insights. The entire ETL (Extract, Transform, Load) and analysis pipeline was built using SQL Server (T-SQL).

### 1. Statistical Analysis in SQL
Instead of relying on external tools, I implemented statistical formulas directly within the database engine.
*   **Pearson Correlation Coefficient**: Manually calculated `r` values to measure the strength of relationships (e.g., Price vs. Ratings) using complex aggregations:
    ```sql
    (n*Sum(XY) - Sum(X)*Sum(Y)) / SQRT( (n*Sum(X^2) - Sum(X)^2) * (n*Sum(Y^2) - Sum(Y)^2) )
    ```
*   **Pareto Analysis**: Calculated the concentration of listings per host, revealing top-heavy market ownership using percentile ranking logic.

### 2. Advanced Data Cleaning & Parsing
The raw dataset contained unstructured text fields requiring sophisticated parsing.
*   **String Manipulation**: Used `PATINDEX`, `SUBSTRING`, and `REPLACE` to extract integers from mixed alphanumeric strings (e.g., extracting "1.5" bathrooms from "1.5 private baths").
*   **Normalization**: Standardized inconsistent neighborhood names to group micro-neighborhoods into statistically significant analysis zones.

### 3. Dynamic Reports & Automation
*   **Stored Procedures**: Created reusable procedures (e.g., `dbo.HostInSameNeighbourhood`) to generate instant neighborhood-specific performance reports without rewriting queries.
*   **Window Functions**: Utilized `ROW_NUMBER()` and `PARTITION BY` to analyze rolling trends in host join dates and to rank listings within neighborhoods.

## 📂 Project Structure
*   **`sql/Airbnb_NYC_Analysis.sql`**: The core analysis engine. Contains 1,300+ lines of SQL code covering data cleaning, transformation, statistical analysis, and business queries.
*   **`notebooks/Airbnb_Correlation_Analysis.ipynb`**: Python notebook used for complementary visual correlation analysis.
*   **`data/listings.csv`**: The primary dataset (sourced from Inside Airbnb).

## 🚀 Key Business Insights & Queries

### 1. The "Superhost" Operational Gap
*Query: Comparative analysis of response rates and acceptance rates using `CASE` statements and Aggregations.*
> **Insight**: Superhosts are not just "nice"—they are operationally superior. They respond to inquiries nearly **30% faster** and have a **27% higher acceptance rate** than standard hosts.

### 2. Market Pricing Strategy
*Query: Rolling averages and price distribution by Neighborhood Group.*
> **Insight**: Manhattan listings average **$212/night**, nearly double that of Queens ($113/night), yet Queens maintains comparable occupancy and satisfaction ratings, representing a potentially higher ROI yield for budget investors.

### 3. Review Sentiment Drivers
*Query: Correlation matrices between specific review categories (Cleanliness, Communication) and Overall Rating.*
> **Insight**: Cleanliness has the highest correlation with positive reviews for private rooms. For shared spaces, "Value" is the dominant driver of satisfaction.

### 4. Investment Analysis: Bear vs. Bull Market (Sensitivity Analysis)
*Query: Financial modeling using percentile distributions (`PERCENTILE_CONT`) to project revenue scenarios.*
*   **Bear Case (Pessimistic)**: Models a downturn scenario (Bottom 25% occupancy & pricing).
*   **Bull Case (Optimistic)**: Models a high-demand scenario (Top 75% performance).

> **Insight**: **Brooklyn** emerges as the "Safe Haven" investment. While Manhattan offers higher peak rewards ("Bull" revenue >$60k/yr), Brooklyn listings show significantly higher resilience in "Bear" scenarios compared to Queens or the Bronx, offering the best risk-adjusted return ratio.

### 5. The "Cash Cow" Strategy
*Query: Filtering for high-velocity listings (>50 reviews) with high yield (>$50k revenue).*

> **Strategy**: The data reveals that the most reliable "Cash Cow" in NYC is not a luxury penthouse, but an **Entire Home/Apt in Brooklyn** (specifically Bedford-Stuyvesant or Williamsburg). These units generate consistent annual revenues exceeding **$50,000** with high occupancy rates, outperforming sporadic luxury rentals in Manhattan when adjusted for vacancy risk.
---
*Author: Shaurya*
*Tools: SQL Server (SSMS), Python, Excel*
