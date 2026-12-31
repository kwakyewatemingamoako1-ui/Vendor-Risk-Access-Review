# Project 2 — Vendor Risk and Access Review Tracker

> **Simulated environment — fictional training data only.**
> Northside Family Clinic, its staff, vendors, contracts, and findings are
> invented for training. No real patient or employee data is used anywhere.

## Project overview

This project builds a simple vendor risk and access review program for
**Northside Family Clinic**, the same fictional 25-staff outpatient clinic
used in Project 1. The clinic runs a cloud EHR and Microsoft 365 and relies
on an outsourced IT provider for day-to-day support.

Project 1 found two problems this project picks up. There was no vendor
register, so nobody could say which vendors had a signed BAA. There was also
no regular access review, and two former staff accounts were still active.
This tracker fixes both gaps in one place.

| Detail | |
|--------|---|
| Review period | 1 to 19 December 2026 (fictional) |
| Owner | Kwakyewa Teming Amoako |
| Clinic contact | Practice Manager |
| Systems reviewed | Cloud EHR, Microsoft 365, billing system |

## At a glance

| Measure | Result |
|---------|--------|
| Vendors reviewed | 12 |
| Critical or High tier | 7 |
| Approved | 5 |
| Approved with conditions | 4 |
| Still in review | 3 |
| Access removals completed | 4 |
| Access levels reduced | 3 |
| Overdue actions being tracked | 6 |

## Contents

- [What I did](#what-i-did)
- [How the tiers work](#how-the-tiers-work)
- [Files in this folder](#files-in-this-folder)
- [Results at a glance](#results-at-a-glance)
- [Skills shown](#skills-shown)

## What I did

1. Listed every vendor the clinic pays or shares data with. That came to 12.
2. Sorted each vendor into a tier based on the data it can touch and how
   much the clinic depends on it.
3. Checked the paperwork for each vendor. That means the contract, the BAA
   or DPA where one is needed, the security questionnaire, and any SOC 2 or
   ISO 27001 report.
4. Gave each vendor an inherent and residual risk rating and recorded what
   still needs to happen before full approval.
5. Ran the first quarterly access review across the EHR, Microsoft 365, and
   the billing system with the Practice Manager and the Nurse Manager.
6. Put every late item into an overdue log with an owner and a next step, so
   nothing sits quietly in an inbox.

## How the tiers work

| Tier | What it means | Review cycle |
|------|---------------|--------------|
| Critical | Holds a lot of patient data, or the clinic stops without it | Every 12 months |
| High | Handles patient, staff, or payment data in a meaningful way | Every 12 months |
| Medium | Limited sensitive data or paper records only | Every 24 months |
| Low | No sensitive data | Every 24 months |

## Files in this folder

| File | What it holds |
|------|---------------|
| `vendor-risk-register.csv` | All 12 vendors with tier, data, paperwork, risk rating, and status |
| `access-review-tracker.csv` | The Q4 2026 access review, decision by decision |
| `evidence-checklist.md` | What evidence each tier needs and what is still missing |
| `vendor-assessment.md` | One completed vendor assessment, worked through in full |
| `overdue-actions-log.csv` | Late items, how late they are, and who is chasing them |
| `weekly-status-report.md` | A filled-in weekly update for the Practice Manager |

## Results at a glance

- 12 vendors tiered. 3 Critical, 4 High, 3 Medium, and 2 Low.
- 5 vendors approved outright and 4 approved with conditions.
- 3 vendors still in review, mainly because BAA paperwork is missing or
  out of date.
- The access review covered the EHR, Microsoft 365, and billing. It closed
  access in 4 places, covering the 2 former staff members from Project 1
  and 1 shared front-desk login.
- 3 access levels were reduced because people had more access than their
  job needs.
- 6 overdue actions are being tracked, and the oldest is 21 days late.

## Skills shown

Third-party risk management, vendor tiering, BAA and evidence tracking,
access reviews and least privilege, overdue follow-up, and plain reporting
for non-technical managers.
