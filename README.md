# DACH Job Market Data Analysis (Excel - Power Pivot)

An interactive **Excel Power Pivot** market study benchmarking **DACH** (Germany, Austria, Switzerland) data roles against the **US**, followed by a focused look at Analyst (**Business Analyst, Data Analyst, and Senior Data Analyst**) roles (97 postings) across skills, pay, remote availability, and hiring channels.

📥 **[Download `DACH Job Market Data Analysis.xlsx`](./DACH%20Job%20Market%20Data%20Analysis.xlsx)**

---

## Key Findings at a Glance

- **Germany drives DACH Volume and Pay:** Germany accounts for **263 of 336** postings (**78.3%**) and carries the highest median disclosed salary (**$108,413 USD**), ahead of Austria (**$89,100**, 19 postings) and Switzerland (**$89,100**, 54 postings).
- **Remote Work is ~4.2× rarer in DACH than the US:** Only **4.46%** of DACH postings overall advertise remote work (vs **18.92%** in the US), though DACH *Analyst* roles specifically are roughly twice as flexible at **9.28%** (9 of 97 postings).
- **SQL & Python lead Analyst Demand:** **SQL** appears in **46.39%** of DACH analyst postings, followed by **Python** (**29.90%**) and **Tableau** (**25.77%**), outpacing **Excel** (**18.56%**) and **Power BI** (**13.40%**).
- **Specialized Tools lead on Pay:** **Looker** and **Go** tie at the top median (**$111,175 USD**) despite appearing in roughly 9–10% of Analyst postings, while **Excel** (**$84,975**) and **Power BI** (**$89,100**) sit noticeably lower.
- **Strong Salary-Scraper Bias:** **88.7%** (86 of 97) of DACH analyst postings come from **Ai-Jobs.net**—explaining why DACH salary disclosure (**97.3%**) far exceeds the US (**62.6%**), why LinkedIn appears only once, and why local German job boards (e.g., StepStone, XING) are underrepresented.

---

## 1. DACH vs. US Market Benchmark

| Region / Country | Job Count | Disclosed Salary Count | Median Salary (USD) | Remote Share % | No-Degree Mention % |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **Austria** | 19 | 17 | $89,100 | 21.05% | 42.11% |
| **Germany** | 263 | 256 | $108,413 | 3.80% | 21.29% |
| **Switzerland** | 54 | 54 | $89,100 | 1.85% | 12.96% |
| **DACH Total** | **336** | **327** | **$105,300** | **4.46%** | **21.13%** |
| **United States** | 25,141 | 15,738 | $118,940 | 18.92% | 18.65% |

![DACH Country Split](./DACH%20Country%20Split.png)

![DACH vs US Benchmark](./DACH%20vs%20US.png)

---

## 2. Top 10 Demanded Skills — DACH Analyst Roles

Filtered to `Business Analyst`, `Data Analyst`, and `Senior Data Analyst` (97 postings) via synced **Report Connections** slicers (`Country` + `Job Title`).

![DACH Top Skills PivotTable & Slicers](./DACH%20Top%20Skills%20Pivot%20Table.png)

![DACH Top Skills Chart](./DACH%20Top%20Skills%20Chart.png)

---

## 3. Pay vs. Demand Trade-Off

Pairs **Median Salary by Skill** (calculated across the one-to-many relationship via DAX `CALCULATE` + `CROSSFILTER(..., Both)`) with **Skill Likelihood %** to separate baseline high-frequency tools from higher-paying niche skills.

*Note: Top-paying specialized tools reflect small posting counts (`Looker` = ~10, `Go` = ~9, `AWS` = ~8 of 97 analyst postings).*

![DACH Skill Pay vs Demand PivotTable & Slicers](./DACH%20Skill%20Pay%20vs%20Demand%20Pivot%20Table.png)

![DACH Skill Pay vs Demand Chart](./DACH%20Skill%20Pay%20vs%20Demand%20Chart.png)

---

## 4. Hiring Channels & Remote Split

Whitespaces in `job_via` were cleaned via **Power Query (`Trim`)**, and duplicate variants (`Elite Job` / `The Elite Job`) were merged into `The Elite Job` (6 postings).

![DACH Remote & Hiring Channels PivotTables & Slicers](./DACH%20Remote%20%26%20Hiring%20Channels%20Pivot%20Table.png)

![DACH Remote & Hiring Channels Chart](./DACH%20Remote%20%26%20Hiring%20Channels%20Chart.png)

---

## Data Model & Technical Architecture

Built with **Power Query**, **Power Pivot**, and **DAX**:

- **ETL (`Power Query`):** Split and unpivoted raw skill lists into a clean dimension table, trimmed and consolidated `job_via` hiring channels, and dropped redundant columns before loading directly to the Data Model.
- **Star Schema (`Power Pivot`):**
  - `fact_job_postings` (1 row per posting, keyed on `job_id`)
  - `dim_job_skills` (1 row per posting–skill pair, linked via `job_id`)
- **Explicit DAX Measures:** `Job Count`, `Disclosed Salary Count`, `Median Salary (USD)`, `Median Salary by Skill` (bidirectional filtering via `CROSSFILTER`), `Skill Likelihood %`, `Remote Share %`, and `No-Degree Mention %`.
- **Interactive Controls:** Synced `Country` and `Job Title` slicers connected across analysis tabs via **Report Connections**.

---

## Data Source & Limitations

- **Source:** Public 2023 job-posting dataset compiled from **Google Jobs** (distributed via [datanerd.tech](https://datanerd.tech/)), normalized to **USD**.
- **Sample-Size Context:** DACH includes 336 total postings (97 analyst postings, and only 19 total in Austria). Subgroup figures—such as Austria's **42.11%** no-degree mention (8 of 19) or Switzerland's median pay (**$89,100**)—reflect a small, **Ai-Jobs.net**-heavy sample rather than the full DACH labor market.
- **Currency & Timeframe:** Salaries reflect 2023 USD figures rather than current local EUR/CHF compensation packages.
