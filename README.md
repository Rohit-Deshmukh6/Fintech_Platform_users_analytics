# Fintech Platform Users Analytics

An interactive **Power BI** analytical suite covering **April 2023 – March 2024** to evaluate user acquisition and activation, geographic and merchant segment performance, user churn, payment reliability, and discount impact on revenue[cite: 3, 4, 5, 6, 7, 8].

## Key Metrics (Apr 2023 – Mar 2024)
| Metric | Value | Notes / Breakdown |
| :--- | :---: | :--- |
| **Total GTV** | `9.56bn` | Peaks near `2.0bn`/month in March 2024 |
| **Total Transactions** | `26.94K` (`27K`) | Instant (Same Day): `13.9K` (`51.4%`) \| Classic (T+3): `13.1K` (`48.6%`) |
| **Fee Revenue** | `196.52M` | Platform fee revenue across the reporting window |
| **Activation Rate** | `84.80%` | `500` Registered → `446` KYC Completed → `424` Activated |
| **Churn Rate** | `49.06%` | `208` Churned (`41.6%`) vs. `216` Active (`43.2%`) registered users |
| **Transaction Success Rate** | `66.48%` | `4K` Failed Transactions (`16.7%` failure rate) |
| **Discount Penetration** | `9.98%` | `8.54M` total revenue foregone (peaking at `1.5M` in March 2024)[cite: 3, 4, 7, 8]

## Dashboard Pages & Visual Preview

### 1. Executive Overview
![Executive Overview](assets/page-1-overview.png)
- **KPI Cards:** Total GTV (`9.56bn`), Total Transactions (`26.94K`), Activated Users (`424`), Fee Revenue (`196.52M`), Churn Rate (`49.06%`), Activation Rate (`84.80%`), Transaction Success Rate (`66.48%`), and Discount Penetration (`9.98%`).
- **Visuals:** Monthly trend of Total GTV and Total Transactions (Apr 2023 – Mar 2024) and Total Transactions by Payment Mode (`Instant (Same Day)` vs. `Classic (T+3)`).
- **Filters:** Transaction Month, State/City, Business Type, and Referral Source[cite: 3].

### 2. Acquisition & Activation Funnel
![Acquisition and Activation Funnel](assets/page-2-funnel.png)
- **Funnel:** `500` Total Registered Users → `446` KYC Completed Users → `424` Activated Users (`84.8%` overall activation).
- **Channel Breakdown:** Activation rate by channel (led by `Organic - Play Store` at `91.57%` and `Partner Channel` at `86.75%`) and grouped counts of Registered, KYC Completed, Activated, and KYC-Done-Not-Activated users by referral source.
- **Filters:** Registration Month, State/City, Business Type, and Referral Source[cite: 4].

### 3. Geographic Analysis (State & City)
![Geographic Analysis](assets/page-3-geography.png)
- **User & Activation View:** Registered Users, Activated Users, Active Users, and Activation Rate by State, alongside Active Users by City (`Gurugram`, `Mysuru`, and `Noida` tied at `12`).
- **GTV View:** GTV by State (led by `Telangana` at `1,346.04M` and `Delhi` at `1,298.24M`) and GTV by City (led by `Hyderabad` at `761.53M` and `Gurugram` at `641.57M`).
- **Filters:** State, City, Business Type, and Referral Source[cite: 5].

### 4. Business Type Performance
![Business Type Performance](assets/page-4-business-type.png)
- **Visuals:** Active Users by Business Type, Activation Rate by Business Type (`Real Estate - Broker` at `97.96%` down to `Retail - Apparel` at `76.67%`), and Average Transaction Amount by Business Type (`499.2K` to `557.33K`).
- **Filters:** State, City, Business Type, and Referral Source[cite: 6].

### 5. Churn & Retention Analysis
![Churn and Retention Analysis](assets/page-5-churn.png)
- **KPIs & Status:** `49.06%` Churn Rate, `208` Churned Users, and account status breakdown (`216` Active / `43.2%`, `208` Churned / `41.6%`, `54` Incomplete KYC / `10.8%`, `22` KYC Done – Not Activated / `4.4%`).
- **Early Churn & Matrix:** Early churners (`1–2` transactions, e.g., `USR00040`, `USR00176`, `USR00201`, `USR00390`, `USR00428`) and a cross-tabulation matrix of Churn Rate across Business Types and Referral Channels.
- **Filters:** State, City, Business Type, and Referral Source[cite: 7].

### 6. Transaction Reliability & Failure Flagging
![Transaction Reliability and Failure Flagging](assets/page-6-transactions.png)
- **KPIs:** `27K` Total Transactions, `4K` Failed Transactions, `66.48%` Transaction Success Rate, and `16.7%` Failed Transactions %.
- **Trends & Flagging:** Monthly transactions by Payment Mode (`Classic (T+3)` vs. `Instant (Same Day)`), monthly trends by Transaction Status (`Success`, `Failed`, `Pending`), and a High Failure Transaction % Flagging Table by `User ID`.
- **Filters:** State, City, Business Type, and Referral Source[cite: 8].

### 7. Discounting & Revenue Foregone
![Discounting and Revenue Foregone](assets/page-7-discounts.png)
- **KPIs:** `9.98%` Discount Penetration Rate and `8.54M` Revenue Foregone.
- **Visuals:** Average Transaction Amount by Payment Mode and Discounted Rate (`No` vs. `Yes`), Discount Penetration Rate by Business Type (`Wholesale - FMCG` highest at `10.92%`), and monthly Revenue Foregone (peaking at `1.5M` in March 2024).
- **Filters:** State, Referral Source, Business Type, and Payment Mode[cite: 8].

## Repository Contents
- `Fintech_Platform_Users_Analytics.pbix` — Power BI report and data model
- `Fintech_Platform_Users_Analytics.pdf` — Exported 7-page report snapshot
- `assets/` — Page images exported from the PDF for documentation
- `README.md` — Project overview, metrics, and page guide[cite: 1, 2, 3, 4, 5, 6, 7, 8]

## How to Open
1. Clone or download this repository.
2. Open `Fintech_Platform_Users_Analytics.pbix` in **Power BI Desktop** to explore interactive cross-filtering across all views[cite: 1, 3, 4, 5, 6, 7, 8].
