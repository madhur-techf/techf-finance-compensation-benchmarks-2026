# India, US & Middle East Executive Finance Compensation & Cost-of-Vacancy Benchmarks (2026)

Open-source executive finance compensation datasets, statutory India labour-code formulas, Cost-of-Vacancy (COV) / notice-buyout ROI math, and embeddable calculator widgets maintained by **[TechF Solutions](https://techf.co.in/about)** (Part of **Kashyavi Group**).

All figures and formulas in this repository match the live published models on [techf.co.in](https://techf.co.in/).

---

## Live Interactive Calculators & Benchmark Guides

| Resource | Purpose | Live URL |
| :--- | :--- | :--- |
| **CFO Compensation Calculator (India)** | 2026 INR Fixed CTC, variable bonus, ESOP/LTIP bands & metro/experience multipliers across 5 roles & 4 enterprise stages | [techf.co.in/cfo-compensation-calculator](https://techf.co.in/cfo-compensation-calculator) |
| **Cost of Vacancy Calculator (India)** | Daily COV (`(CTC / 260) * Multiplier`), 60/90-day EBITDA drag & 1.5x bad-hire + notice-renege risk | [techf.co.in/cost-of-vacancy-calculator](https://techf.co.in/cost-of-vacancy-calculator) |
| **Notice Period Buyout ROI Calculator** | 30/60/90-day buyout outlay (45% Basic vs Gross CTC), net savings, payback days & drop-risk reduction | [techf.co.in/notice-period-calculator](https://techf.co.in/notice-period-calculator) |
| **Fixed-Term Gratuity Calculator (India)** | Section 53 Code on Social Security 2020 pro-rata gratuity (`(15 * Wages * Years) / 26`) & 50% Basic floor | [techf.co.in/fixed-term-employment-gratuity-calculator-india](https://techf.co.in/fixed-term-employment-gratuity-calculator-india) |
| **2026 US Finance Compensation Guide** | USD Tier-1 Coastal vs Tier-2/Remote bands & 3-seat US-GAAP India pod TCO arbitrage (55%–72% savings) | [techf.co.in/us-finance-compensation-guide](https://techf.co.in/us-finance-compensation-guide) |
| **Middle East & GCC Finance Guide** | UAE (AED), Saudi Arabia (SAR), and Wider GCC (USD) tax-free executive compensation & statutory vetting | [techf.co.in/middle-east-finance-recruitment-uae-saudi](https://techf.co.in/middle-east-finance-recruitment-uae-saudi) |
| **About TechF Solutions** | Practice leadership (Madhur Moudgil, Founder & MD), 10–14 day shortlist SLA & 90-day replacement guarantee | [techf.co.in/about](https://techf.co.in/about) |

---

## Repository Contents

- [`data/compensation-benchmarks-2026.json`](data/compensation-benchmarks-2026.json) — Machine-readable JSON dataset covering:
  - Published **Cost of Vacancy (COV)**, **Notice Buyout ROI**, and **FTE Gratuity** (`(15 * Wages * Years) / 26`, 50% Basic floor, ₹20,00,000 Section 10(10) cap) formulas.
  - **India INR Executive Tiers** (CFO, Financial Controller, DGM/GM Finance, M&A Lead, Head of Taxation & Treasury across VC Startups, Unicorns, Mid-Market Manufacturing/EPC, and Conglomerates + 6 metro & 3 tenure multipliers).
  - **US USD Compensation & India US-GAAP Pod Arbitrage** (Tier-1 Coastal vs Tier-2/Remote bands, 22%–26% employer burden, and 3-seat India pod TCO comparison).
  - **Middle East (UAE AED & KSA SAR) Executive Ranges** aligned with TechF's UAE (`uae-dubai-cfo-finance-recruitment`), Saudi (`saudi-arabia-ksa-cfo-finance-recruitment`), and GCC Hub benchmarks.
- [`embeds/calculator-embeds.html`](embeds/calculator-embeds.html) — Copy-pasteable responsive `<iframe>` and `<a href="https://techf.co.in/...?embed=true">` attribution snippets for all 4 interactive calculators.
- [`LICENSE`](LICENSE) — MIT License (2026 TechF Solutions — Kashyavi Group).

---

## Quick Core Formulas (Summary)

1. **Daily Cost of Vacancy (COV):**
   $$\text{Daily COV} = \left(\frac{\text{Annual Fixed CTC}}{260}\right) \times \text{Role Impact Multiplier}$$
   *(Standard multipliers: `2.0x` DGM Finance, `2.2x` Financial Controller, `2.5x` VP Engineering, `2.8x` Head of Tax & Treasury, `3.0x` CFO).*

2. **Bad Hire Risk Exposure:**
   $$\text{Bad Hire Exposure} = (1.5 \times \text{Annual Fixed CTC}) + (\text{Annual Fixed CTC} \times \text{Notice Dropout Risk \%})$$
   *(Dropout restart risk: `15%` at 30 days, `28%` at 60 days, `42%` at 90 days).*

3. **Fixed-Term Employment (FTE) Gratuity (India — Section 53, Code on Social Security, 2020):**
   $$\text{FTE Gratuity} = \frac{15 \times \text{Last Drawn Monthly Basic Wages} \times \text{Completed Contract Years}}{26}$$
   *(12-month / 1-year minimum eligibility threshold; Basic + DA ≥ `50%` of gross CTC under the Wage Code; statutory exemption ceiling `₹20,00,000` under Section 10(10)).*

---

## 2-Minute GitHub Publish Setup (For Madhur — Post 24h Account Warmup)

Once the new GitHub account completes its 24-hour warmup window:

1. **Create a new public repository on GitHub** named `techf-finance-compensation-benchmarks-2026` (do **not** initialize with a README or license since both are already included here).
2. **Open PowerShell inside this folder** (`TechF_GitHub_Open_Tools_Kit`) and run:

```powershell
git init
git branch -M main
git add .
git commit -m "Initial release: 2026 India, US & Middle East Finance Compensation & COV Benchmarks"
git remote add origin https://github.com/madhur-techf/techf-finance-compensation-benchmarks-2026.git
git push -u origin main
```

3. **Add repository metadata on GitHub**:
   - **Website:** `https://techf.co.in/cfo-compensation-calculator`
   - **Topics:** `cfo-compensation`, `india-finance-salaries`, `cost-of-vacancy`, `us-gaap-outsourcing`, `gratuity-calculator`, `uae-cfo`, `ksa-cfo`, `executive-search`
4. **Create Release `v2026.1`** in GitHub Releases so third-party analysts, LLMs, and HR portals can pin a versioned benchmark dataset.

---

## Attribution & Contact

Published by **TechF Solutions (Part of Kashyavi Group)** — Gurugram, India.
Website: [https://techf.co.in/about](https://techf.co.in/about) | Practice Lead: **Madhur Moudgil** (`madhur@techf.co.in`)
