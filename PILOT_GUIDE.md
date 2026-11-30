# Audience Pilot & Visualization Trust Evaluation Guide

> **Lead:** Bobbi Perry (with all teammates supporting)  
> **Proposal Reference:** `CPS_5745_Final_Project_Proposal.pdf` (Sections II, IV, Table II)  
> **Literature Basis:** Wang et al., *"Do You 'Trust' This Visualization? An Inventory to Measure Trust in Visualizations"*, IEEE TVCG / VIS 2026

This guide runs the **5-person audience pilot** required before final release and presentation. It directly tests whether first-time, budget-conscious U.S. shoppers can use the app unaided, trust where the numbers come from, and compare the deterministic calculated summary against the AI-drafted explanation. **Human pilot sessions (`P1–P5`) must be completed and logged in Section 5 before reporting human pilot results.**

---

## 0. Project 1 Recovered Feedback Log (Proposal Section III-A)

Per Section III-A of `CPS_5745_Final_Project_Proposal.pdf`, record any verified anonymous classmate notes recovered from Project 1 presentations and link each to a Project 2 artifact and change:

| Feedback Type | Anonymous Note (No Names) | Linked Project 1 Artifact (`A1–A3`) | Design or Presentation Change Applied |
|---|---|---|---|
| Instructor (`F1`) | Include other makes so buyers have options beyond Ford. | `A1–A3` | Added Equinox, CR-V, RAV4, and Rogue across Views 1–9; Task 1 tests finding a non-Ford listing. |
| Team (`F2`) | Focus on the U.S. market (USD, miles, 4 Census regions; state source & date upfront). | `A1–A3` | Switched to U.S. Craigslist + CarGurus, USD, miles, 4 Census regions, and masthead source/date pills. |
| AI Review (`A1–A3`) | Keep age & mileage ideas; adapt 3D into 2D linked to records; use counts & gaps instead of RMSE. | `A1`, `A2`, `A3` | Replaced 3D scatter with linked 2D View 4 + View 9 shortlist, and added View 5 matched strata & counts. |
| Classmate Note 1 *(fill if recovered)* | | | |
| Classmate Note 2 *(fill if recovered)* | | | |

---

## 1. Setup Before Each Session
1. Open the app (`http://127.0.0.1:5000/` if running `python server.py` with Gemini AI, or `http://127.0.0.1:8000/` via `python -m http.server`).
2. Click **Reset everything** in the sticky filter bar so every participant starts from identical defaults (`$15,000` cap, all 5 SUVs, `2016–2019`, `0–125,000 mi`, `All U.S.`).
3. Have a stopwatch/timer ready and avoid coaching during the tasks unless the participant gets stuck (log any help given).

---

## 2. Three Shopper Tasks (From Proposal Section IV)

Ask each participant (5 classmates or target first-time buyers) to complete these tasks out loud without hints:

| Task | Prompt to Give the Participant | Success Criteria |
|---|---|---|
| **Task 1: Find a non-Ford alternative** | *"At the starting `$15,000` budget, find a compact SUV other than a Ford Escape and pick a specific listing."* | Participant identifies a non-Ford SUV (e.g., Chevrolet Equinox, Nissan Rogue, Honda CR-V, Toyota RAV4) and opens/selects an exact record in View 4 or View 9. |
| **Task 2: Explain a trade-off** | *"Compare that alternative to a Ford Escape and name one trade-off."* | Participant cites a real data trade-off (e.g., lower asking price at higher odometer miles, older model year, `Unknown` condition, or regional availability). |
| **Task 3: Identify source, date & trust** | *"Where do these numbers come from, and what date range do they cover?"* | Participant locates the masthead trust strip / View 1 comparison (`Austin Reese Kaggle (Fall 2026 Craigslist extract)`, `2026-09-30 to 2026-11-03`, plus `CarGurus (Mital)`, `2017-03-31 to 2020-09-13`). |

**Bonus Explainer Check (Standard Caption vs. Gemini AI):**  
Step the budget from `$12,500` to `$15,000`, then show the participant both:
1. The **Verified Local Caption + Best-Case Scenario**
2. The **Gemini AI Chart Explanation + Best-Case Scenario**  
Ask: *"Are both accurate to the chart, and which one is clearer for a first-time buyer?"*

**Proposal Target:** At least **4 of 5 participants** complete Task 1 and Task 2 **unaided**.

---

## 3. Wang et al. (VIS 2026) Trust Inventory

After the tasks, ask participants to rate the four validated **Trust in Visualization** items on a **6-point Likert scale** (`1` = Strongly Disagree, `2` = Disagree, `3` = Slightly Disagree, `4` = Slightly Agree, `5` = Agree, `6` = Strongly Agree):

| # | Item (Wang et al., Table I) | Direction | Scoring Formula |
|---|---|---|---|
| 1 | *"I find this visualization easy to understand."* | Positive (`+`) | Raw score (`1–6`) |
| 2 | *"I find this visualization difficult to use."* | Negative (`−`) | Reverse-coded (`7 − score`) |
| 3 | *"I am skeptical about the information presented in this visualization."* | Negative (`−`) | Reverse-coded (`7 − score`) |
| 4 | *"I trust this data."* | Positive (`+`) | Raw score (`1–6`) |

**Composite Visualization Trust Score (`1.0–6.0`):**  
`Trust Score = (Q1 + (7 - Q2) + (7 - Q3) + Q4) / 4`

*(Optional Individual Control — Wang et al. General Trust Disposition, same 6-point scale: "Have a good word for everyone", "Retreat from others" [reverse], "Avoid contacts with others" [reverse], "Respect others".)*

Finally, collect **one anonymous comment**: *"What was clearest, and what was most confusing?"*

---

## 4. Pre-Pilot Dry Run & Label Revisions (Automated Walkthrough — Not Human Participant Data)

> **Transparency Note:** The walkthrough below is an automated pre-pilot verification against the live data and UI before running the 5 human participants (`P1–P5`). Human pilot rows in Section 5 remain blank until your team tests 5 real classmates or target shoppers.

### Verified Walkthrough Results for the 3 Shopper Tasks (`$15,000` Reset State, Fall 2026 Extract)
| Check | Verified Result Observed in App & Dataset | Status |
|---|---|---|
| **Task 1 (Find non-Ford option)** | At `$15,000`, `623` non-Ford listings qualify out of `1,095` total. **`Nissan Rogue` leads non-Ford budget share (`272/303` = `89.8%`, median `$10,800`), while `Chevrolet Equinox` offers more qualifying listings and a lower median (`290/335` = `86.6%`, median `$10,000`)**; `Toyota RAV4` (`29/161` = `18.0%`) and `Honda CR-V` (`32/194` = `16.5%`) sit higher. Selecting a point in View 4 (e.g., `CL-1023`, `2016 Nissan Rogue`, `118,000 mi`, `$2,000`, `ID`, `Good`) highlights the row in View 9 and loads its model-level EPA assumed MPG in View 8. | **Verified** |
| **Task 2 (Explain a trade-off)** | Two clear trade-offs appear directly from the charts: **(1) Price vs. condition/mileage:** e.g., `CL-1280` (`2019 Nissan Rogue`, `TX`, `$2,000`, `75,000 mi`) lists condition as `Unknown`, requiring inspection. **(2) Brand premium in View 5:** Controlling for identical model years and 25k-mile bands (`≥15/side`), Rogue runs `+$1,342` (`7` strata) and Equinox runs **`+$1,747` more expensive** than Escape (`10` strata), whereas CR-V (`+$8,677`, `7` strata) and RAV4 (`+$8,930`, `4` strata) carry steeper premiums. Matching controls for age and mileage only, not reliability. | **Verified** |
| **Task 3 (Identify source & date)** | Top masthead pills show **`Data source: Austin Reese Kaggle (Fall 2026 Craigslist extract)`** and **`Listing dates: 2026-09-30 to 2026-11-03`** (`1,486` rows across `47` states/DC); View 1 shows **`CarGurus (Mital)`** (`2017-03-31 to 2020-09-13`, `79,483` rows) explicitly as historical context from an earlier period alongside Craigslist, and Method Section 1 explains the update from the proposal's May 2021 `v10` extract (`1,633` rows). | **Verified** |
| **Caption vs. AI Explainer Check** | Stepping `$12,500 → $15,000` updates qualifying count from `881` to `1,095` (`+214`). Numeric facts are computed directly by `core.js` without `undefined`, separating Rogue's `89.8%` budget share (`272/303`, median `$10,800`) from Equinox's `290/335` volume (`median $10,000`); when live AI runs via local `server.py`, AI prose is screened for matching fact IDs and dollars. | **Verified** |

### Confusing Labels Caught & Revised During Dry Run
1. **View 2 (`index.html`, `v2_spread.js`):** Replaced `"interquartile range"` / `"Pool n"` / `"Q25–Q75"` with plain-English **`"middle 50% of prices"`**, **`"Listings"`**, and **`"25th pct"` / `"75th pct"`** for shoppers unfamiliar with statistics terms.
2. **View 5 (`index.html`, `v5_gaps.js`):** Replaced `"strata"` / `"Stratum gap"` with **`"matching year & mileage groups"`** and **`"Price gap"`** so non-technical shoppers immediately understand the comparison.
3. **Masthead Trust Strip (`main.js`):** Changed `"Source:" / "Dates:" / "Cohort:"` to **`"Data source:"` / `"Listing dates:"` / `"Sample size:"`** so Task 3 answers jump off the top of the page.
4. **View 9 (`index.html`):** Clarified `"load its MPG in View 8"` to **`"highlight that exact car in View 4 and estimate its yearly fuel cost in View 8."`**

---

## 5. Human Pilot Results Log (Record Without Names)

| Participant | Task 1 (Non-Ford) | Task 2 (Trade-off) | Task 3 (Source/Date) | Time (sec) | Help Needed? | Trust Score (`1–6`) | Caption vs. AI Preference | Anonymous Comment (Clear / Confusing) |
|---|---|---|---|---|---|---|---|---|
| P1 *(pending human test)* | | | | | | | | |
| P2 *(pending human test)* | | | | | | | | |
| P3 *(pending human test)* | | | | | | | | |
| P4 *(pending human test)* | | | | | | | | |
| P5 *(pending human test)* | | | | | | | | |

---

## 6. Post-Pilot Revision Checklist
- [ ] Summarize completion rate (`X / 5` unaided), median time, and mean Trust Score.
- [ ] Identify the single most common point of confusion across the 5 comments.
- [ ] Revise the unclear label, control, or caption in the relevant `v*.js` or `explainer.js` file.
- [ ] Repeat the affected task(s) on the revised version and report before/after evidence in the final presentation.
