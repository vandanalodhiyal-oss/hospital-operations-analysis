# Hospital Patient Treatment & Management System

An end-to-end healthcare analytics project analyzing **10,000 registered patients**, **50,000 hospital admissions**, and **₹188.87 Cr in total billing** (2020–2024) to optimize bed utilization, revenue recovery, and doctor workload.

## Tools & Workflow
* **Python:** Cleaned multi-table healthcare records, standardized date/billing formats, and performed initial EDA.
* **SQL:** Joined patient, admission, treatment, doctor, and billing tables to validate conversion rates, department revenue, and pending bill totals.
* **Power BI:** Built a 4-page interactive clinical & financial dashboard with custom DAX measures, cross-page slicers (`Year`, `Department`, `Room Type`), and bookmark reset buttons.
* **Canva:** Designed an executive presentation summarizing operational bottlenecks and recovery recommendations.

## Key Portfolio Metrics
* **Patient Funnel:** `10K` Registered Patients | `50K` Total Admissions & Treatments | `99.27%` Patient Conversion
* **Financial Performance:** `₹188.87 Cr` Total Billed | `₹141.59 Cr` Net Payable | `₹47.28 Cr` (`25.03%`) Insurance Cover
* **Collection Risk:** `₹35.36 Cr` (`24.97%`) Pending Revenue across Cash, Card, and EMI payment modes
* **Clinical Operations:** `200` Doctors | `7.46 Days` Average Length of Stay (General Ward leads volume; ICU has longest duration)

## Dashboard Pages
1. **Executive Overview:** Patient journey milestone tracker (`Registration` → `Admissions` → `Treatments` → `Insurance` → `Net Billing`), monthly admission trends, and key operational insights.
2. **Clinical Operations & Bed Utilization:** Age/gender demographics (`50.09%` Male, `49.91%` Female), room-type utilization (`General`, `Private`, `ICU`), and treatment cost breakdown (`Medication`, `Emergency`, `Surgery`, `Therapy`).
3. **Revenue, Insurance & Billing Analytics:** 5-year revenue trend (2020–2024), department-wise billed vs net payable, payment mode split, and a granular **Pending Bills Watchlist**.
4. **Doctor Performance & Workload Analytics:** Top 10 busiest doctors, admissions by department (`Oncology`, `Pediatrics`, `Cardiology` leading), and doctor-level average stay summary.

### Dashboard Previews
![Executive Overview](overview.jpeg)
![Clinical Operations](clinical_operations.jpeg)
![Revenue and Billing](revenue_billing.jpeg)
![Doctor Performance](doctor_performance.jpeg)

## Key Recommendations
1. **Accelerate Pending Bill Recovery:** Prioritize collection follow-ups on the `₹35.36 Cr` pending balance, especially high-ticket Cash and Card dues.
2. **ICU & Bed Capacity Planning:** Optimize bed turnover for General Ward (highest volume) and ICU (longest stay duration of `7.49 days`).
3. **Balance Doctor Workload:** Redistribute OPD and admission loads across top-utilized departments like Oncology and Pediatrics to prevent physician burnout.
