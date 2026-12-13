# Fintech Platform Users Analytics

An interactive **Power BI** analytical suite covering **April 2023 – March 2024** to evaluate user acquisition and activation, geographic and merchant segment performance, user churn, payment reliability, and discount impact on revenue[cite: 3, 4, 5, 6, 7, 8].

## Key Metrics (Apr 2023 – Mar 2024)
| Metric | Value | Notes / Breakdown |
| :--- | :---: | :--- |
| **Total GTV** | `9.56bn` | Peaks near `2.0bn`/month in March 2024[cite: 3] |
| **Total Transactions** | `26.94K` (`27K`) | Instant (Same Day): `13.9K` (`51.4%`) \| Classic (T+3): `13.1K` (`48.6%`)[cite: 3, 8] |
| **Fee Revenue** | `196.52M` | Platform fee revenue across the reporting window[cite: 3] |
| **Activation Rate** | `84.80%` | `500` Registered → `446` KYC Completed → `424` Activated[cite: 3, 4] |
| **Churn Rate** | `49.06%` | `208` Churned (`41.6%`) vs. `216` Active (`43.2%`) registered users[cite: 3, 7] |
| **Transaction Success Rate** | `66.48%` | `4K` Failed Transactions (`16.7%` failure rate)[cite: 3, 8] |
| **Discount Penetration** | `9.98%` | `8.54M` total revenue foregone (peaking at `1.5M` in March 2024)[cite: 3] |

## Dashboard Views & Analytical Modules
1. **Executive Overview:** Tracks Total GTV, Total Transactions, Activated Users, Fee Revenue, Churn Rate, Transaction Success Rate, Discount Penetration, monthly GTV/transaction trends, and payment mode split[cite: 3].
2. **Acquisition & Activation Funnel:** Compares Registered, KYC Completed, Activated, and KYC-Done-Not-Activated users across channels (`Organic - Play Store` at `91.57%` activation down to `Referral` at `76.79%`)[cite: 4].
3. **Geographic Analysis (State & City):** Breaks down user counts, activation rates, and GTV across Indian states (led by Telangana at `1,346.04M` and Delhi at `1,298.24M`) and cities (led by Hyderabad at `761.53M` and Gurugram at `641.57M`)[cite: 5].
4. **Business Type Performance:** Compares activation rates (`Real Estate - Broker` at `97.96%` down to `Retail - Apparel` at `76.67%`) and average transaction amounts (`499.2K`–`557.33K`) across 12 business categories[cite: 6].
5. **Churn & Retention Analysis:** Monitors churn rate (`49.06%`), account status distribution, early churners (`1–2` transactions), and churn rates by business type vs. acquisition channel[cite: 7].
6. **Transaction Reliability & Failure Flagging:** Tracks total vs. failed transactions, payment mode volumes, monthly transaction status trends, and a high-failure user flagging table[cite: 8].
7. **Discounting & Revenue Foregone:** Analyzes discount penetration (`9.98%`), revenue foregone (`8.54M`), average ticket size by payment mode and discount flag, discount rates by business type, and monthly revenue foregone.

## Repository Contents
- `Fintech_Platform_Users_Analytics.pbix` — Power BI report and data model[cite: 1]
- `Fintech_Platform_Users_Analytics.pdf` — Exported report snapshot[cite: 2]
- `README.md` — Documentation and analytical summary

## How to Open
1. Download or clone the repository.
2. Open `Fintech_Platform_Users_Analytics.pbix` in **Power BI Desktop** to interact with slicers (`State`, `City`, `Business Type`, `Referral Source`, `Payment Mode`, and month/year filters)[cite: 3, 4, 5, 6, 7, 8].
