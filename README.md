# P1 Pilot Tracker: real-time raw material availability (PPG Shildon)

A simple tool for running the **P1 pilot** described in the *Raw Material Visibility Proposal*.
It is one HTML file. There is nothing to install and no server. Open `p1-pilot-tracker.html` in Edge or Chrome on the cell PC or tablet.

## The problem it supports
Material is pre-charged into a batch, but production admin only down-dates it in Oracle 2–4 days later.
Until then Oracle still shows that material as available, so new batches are planned against stock that has already been used.

**Pilot fix:** at pre-charge, the operator RF-transfers the material from `SEAL PROD` to a `P1` locator that is excluded from planning.
Admin later down-dates from P1 with the batch/lot reference.
This tracker is the paper trail and scoreboard for that process.

## Tabs
| Tab | Who | What |
|---|---|---|
| 1. Pre-charge | Operator | Log each charge: item, lot, qty (kg/drum), batch, and whether the RF transfer to P1 was done. Answering "No" to the RF question logs an exception automatically. |
| 2. Awaiting admin issue | Production admin | Everything in P1 that still needs down-dating, oldest first and colour-coded by age (green <24h, amber 24–48h, red >48h). Click **Down-dated**, **Partial** or **Reverse**. Also shows the P1 balance per item. |
| 3. Daily reconciliation | Cell leader / admin | Enter what Oracle shows in P1 for each item. Variances are calculated and logged as exceptions automatically. |
| 4. Exceptions | Anyone | Missed RF transfers, wrong qty or lot, cancellations, "stock not found" and batch delays, with minutes lost. |
| 5. KPIs | Sponsor | Avg charge → down-date time, % down-dated within 24h, RF compliance, exceptions, delays, operator time study and a weekly summary, compared with your baseline. These map to the five measures on slide 6. |
| 6. Pilot gates | Sponsor | Checklist of every gate in the proposal: Prepare → Validate → Approve (Oracle, supply chain, production admin, Quality) → 4-week pilot → Decide. Each tick records who confirmed it and when. |
| Data / backup | Owner | CSV exports for Excel, plus full JSON backup and restore. |

## Important
- **Data stays in the browser on the device you use.** Use one agreed PC for the pilot and download a JSON backup to the shared drive every day.
- Click **Load demo data** to try it out, then **Clear all data** before you go live.
- The tracker does not connect to Oracle. It is a parallel log to prove (or disprove) the process during the pilot.
- No live change to the process until the decision gate on the *Pilot gates* tab is signed off.

## Suggested daily routine (draft SOP)
1. **Operator, at pre-charge:** RF transfer SEAL PROD → P1 (item, lot, qty), then log it on tab 1.
2. **Admin, when the batch is processed:** down-date from P1 in Oracle with the batch/lot reference, then click **Down-dated** on tab 2.
3. **End of shift:** check tab 2 for red (>48h) lines and chase them.
4. **Once a day:** run the P1 on-hand query in Oracle and complete tab 3.
5. **Weekly:** review tab 5 with the sponsor, export the CSVs and tick the week's review on tab 6.

---

# Seal Production Dashboard (Tier 1 / Tier 2)

`seal-production-dashboard.html` is a single-file dashboard built from the **Seal Production Planner** workbook (`Seal_Prod_Planner_*.xlsx`).
Open it in Edge or Chrome. It does not need a server or an internet connection.

| Tab | Meeting | What it shows |
|---|---|---|
| Tier 1: Daily | Daily stand-up | The week's KPIs (planned, complete, kg attainment, in progress, not started, hold, SGR/adjusting, carried in), batches by status in process order, a **Needs attention** list (hold, SGR, adjusting, still to raise, shortage/priority/rework, repeat adjustments), line status with schedule +/-, and the full batch board, which you can filter by status or text |
| Tier 2: Weekly review | Weekly review | KPIs compared with the 4-week average, kg completed vs planned, plan attainment against a target you can change, right first time, carry-over and holds, a line-by-week attainment heatmap, top items by kg and a weekly summary table |
| Batch search | Either | Find any BX ref, item, fill ref or comment across every weekly sheet, then jump to that week |

**Keeping it up to date:** click **Load updated planner (.xlsx)** and pick the latest planner. Each browser remembers the last file it loaded. **Use built-in data** switches back to the copy embedded in the file.

**How the figures are worked out:** each weekly sheet (`W49-25` … `W51(p)`) is one week. *Complete* = STATUS "Complete". *Carried to next wk* = "CO 2 Nxt Wk". kg comes from the QTY column. *Right first time* = completed batches with No. ADJ blank or 0. *Carried in* = a BX ref that was also on an earlier week's plan.
