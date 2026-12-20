![NileCare](banner.svg)

# NileCare — Partner Clinic Pilot Kit

Coordination-only intake and follow-up for partner clinics: pipeline stages
with SLAs, a daily brief, checklists and bilingual (AR/EN) reply scripts.
**No diagnosis, no medical advice** — enforced in code, not just promised.

![NileCare demo — synthetic data](docs/screenshot.svg)

## What it does

Tracks medical-travel inquiries from first contact to follow-up in a local
JSON file you control: who enquired, from which country, for which service,
in which language, with what travel window — and whether they consented to be
contacted. It flags cases that sit too long in a stage and produces a daily
brief of what needs action today. Clinical questions are forwarded to the
clinic verbatim; quotes are relayed only exactly as the clinic approved them.

## The problem

Clinics and coordinators handling inquiries across Instagram, WhatsApp and
email lose cases between channels, reply inconsistently in two languages, and
risk crossing the line from coordination into medical advice — or quoting
prices/availability nobody approved. A generic CRM tracks deals; it does not
refuse medical fields or force a clinic-approved note before a quote goes out.

## How it works

1. **Intake with guardrails** — required fields (name, contact, country,
   service requested, language `ar`/`en`, travel window) and
   `consent_to_contact` must be true before anything is stored. Medical
   fields (`diagnosis`, `symptoms`, `prescription`, `medical_history`,
   `treatment_plan`, `lab_results`) are **refused** with an error.
2. **One-step pipeline** — `new → qualified → clinic_review → quote_sent →
   confirmed → follow_up → closed` (or `lost`, with a mandatory reason).
   Stages cannot be skipped.
3. **Approval notes** — moving to `quote_sent` requires a note confirming the
   clinic approved the quote; `confirmed` requires what the clinic actually
   confirmed. No invented availability.
4. **SLA overdue flags** — each stage has a max-days SLA (e.g. `new` 1d,
   `clinic_review` 3d); the daily brief lists overdue cases oldest-first.
5. **Scripts & checklists** — AR/EN copy-paste replies (`templates/`), a
   quote checklist and a consent/privacy checklist, including a
   medical-question deflection script.

## Quick start

Requires Python 3.9+ only — no installs, no network, no API keys.

```bash
cp examples/sample_cases.json cases.json
python3 nilecare.py --db cases.json list
python3 nilecare.py --db cases.json brief
python3 nilecare.py --db cases.json add examples/intake_example.json
python3 -m unittest test_nilecare -v
```

## Example output (synthetic demo, actually run 2026-12-20)

```text
demo0001  clinic_review  Demo Patient A (fictional)  UAE           dental implant consultation
demo0002  new            Demo Patient B (fictional)  Saudi Arabia  aesthetic consultation
demo0003  confirmed      Demo Patient C (fictional)  Kuwait        eye surgery consultation
3 case(s)

# NileCare Daily Brief — 2026-12-20
Total cases: 3 | Overdue: 1
Pipeline: new=1 · qualified=0 · clinic_review=1 · quote_sent=0 · confirmed=1 · follow_up=0 · closed=0 · lost=0

## Overdue — act today
- [demo0001] Demo Patient A (fictional) (UAE, en) — dental implant consultation —
  stage=clinic_review for 6d (SLA 3d, 3d overdue)

Reminder: coordination only — no diagnosis/medical advice; quotes only as approved by the clinic.
```

## Features

- Medical-field refusal and consent gate at intake
- Stage machine with mandatory notes where money/commitment is involved
- Per-stage SLAs and an overdue-first daily brief
- Bilingual AR/EN reply scripts, quote + consent/privacy checklists
- Local JSON storage only — no cloud, no WhatsApp automation, no payments

## Tech stack

Python 3 standard library only · JSON/Markdown · fully offline

## Tests

7/7 unit tests passing (`python3 -m unittest test_nilecare -v`, run
2026-12-20): valid intake, medical-field refusal, no-consent refusal,
language/date validation, one-step pipeline with approval notes,
lost-requires-reason, overdue + brief generation.

## Original vs ready-made (honest)

Original, dependency-free code — not a fork. Ready-made alternatives are
generic CRMs (HubSpot, Pipedrive) or medical-tourism platforms: more features,
but paid, cloud-hosted, and none of them hard-refuses clinical data or
requires clinic-approval notes before quoting. NileCare is deliberately the
lightweight coordination layer for a pilot with one partner clinic, where the
guardrails matter more than features. It is not an EHR, not a booking system
and not a payment processor, and it must not be used for clinical decisions.

## Where it sits in the lead pipeline

GCC prospect research → ReachPilot (cleanup) → LeadPro (pipeline/CRM) →
sector kits. NileCare is a **sector application** at the same final stage as
Roofing AI Operations, specialised for clinic coordination instead of
inspections — same discipline (consent first, human approves, audit-friendly),
different guardrails.

## Status (honest)

Working pilot kit, tested end-to-end on synthetic cases. Pre-revenue: no
partner clinic signed yet, and legal/privacy review is still required before
any live use with real inquiries.

## Privacy note

This repository contains no client data, no prospect lists, no credentials and
no personal contact details. All demo/sample data is synthetic (`example.com`
addresses, fictional names and businesses).

---

Part of the portfolio of **Enjy Alkady** — AI operations & automation for small
businesses (Egypt / GCC). More projects: https://github.com/enjyalkady1988155-design
