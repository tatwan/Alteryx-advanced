# Alteryx Designer — Advanced

A two-day, hands-on Alteryx Designer course for the Finance Department of the
Zakat, Tax and Customs Authority (ZATCA).

It continues directly from the Intermediate course: everything built there by
hand is industrialised here into reusable, deployable components.

---

## The course

| Day | Modules | Covers |
|---|---|---|
| **1** | 1–4 | Architecture and performance · dynamic and schema-aware design · standard macros · batch macros |
| **2** | 5–10 | Iterative macros · Analytic Apps · external data (XML, JSON, APIs) · reliability and error handling · operational handover · capstone |

**Prerequisite:** the Intermediate course, or equivalent fluency with joins,
unions, parsing and reporting.

Participants who missed Intermediate are not stranded — `data/prebuilt/` carries
correct Intermediate outputs so they can start clean.

---

## What is here

```
├── Advanced Day 1 Outline.md          participant handout — print to PDF
├── Advanced Day 2 Outline.md          participant handout — print to PDF
├── images/                            screenshots referenced by the handouts
├── macros/                            empty; participants build here
├── data/                              the lab data pack
│   ├── README.md                      every field, and every intentional defect
│   ├── monthly_extracts/              24 files with deliberate schema drift
│   ├── ubl_invoices/                  UBL 2.1 e-invoice XML
│   ├── api_samples/                   offline JSON: token, paginated, errors
│   └── prebuilt/                      correct Intermediate outputs
├── generator/
│   ├── make_advanced_data.py          seeded — reproduces the data pack exactly
│   ├── crosscheck_advanced.py         100 assertions tying data to the handouts
│   └── source/                        Intermediate inputs the generator reads
└── instructor/                        NOT for participants
    ├── Advanced Instructor Notes.md   timings, answer keys, friction points
    ├── Trial Licence and Environment Briefing.md   send to client IT
    └── reference/                     the approved scope deck
```

There is no slide deck for this course — handouts and instructor notes only.

---

## Delivering it

1. **Send `instructor/Trial Licence and Environment Briefing.md` to the client's
   IT team** at least a week ahead. Two items matter more here than in the
   Intermediate course: whether a standard account can install a packaged macro
   (`.yxi` writes to `%APPDATA%\Alteryx\Tools`), and whether the trial licence
   is still valid for this cohort.
2. Insert screenshots into the two outlines, then print each to PDF.
3. Copy this folder to each machine as the participant folder, **excluding
   `instructor/` and `generator/`**.
4. Every API lab runs offline against local sample files. The one live endpoint
   is optional and clearly marked.

---

## Regenerating the data

```bash
python3 generator/make_advanced_data.py     # rewrites data/
python3 generator/crosscheck_advanced.py    # expect: 100 checks, 0 failures
```

Both need `openpyxl` and run from anywhere. `generator/source/` carries the
Intermediate files this generator reads, so the repository is self-contained.

> **Every Checkpoint figure in the handouts is computed from this data.** Read
> `AGENTS.md` before touching the generator.

---

## Notes

No real taxpayer data is present. All identifiers, names and amounts are
generated; the UBL invoices are structurally realistic but entirely synthetic.
