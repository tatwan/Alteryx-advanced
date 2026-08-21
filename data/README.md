# ZATCA Alteryx Advanced — Data Pack

Synthetic data for the two-day Advanced Alteryx Designer course. No real
taxpayer data. Built on the same case study as the Intermediate cohort, so the
identifiers line up across both courses.

Regenerate with `generator/make_advanced_data.py` (seeded — output is identical
every run). It reads the Intermediate pack, so keep the two together.

---

## `prebuilt\` — Intermediate outputs

A safety net. A participant who missed the Intermediate cohort, or whose
workflow does not reproduce the checkpoints, starts here instead of falling
behind on day one.

| File | Rows | Notes |
|---|---|---|
| `registry_clean.csv` | **1,200** | Deduplicated, trimmed, statuses conformed to 3 values |
| `returns_blended.csv` | **4,350** | Returns joined to registry on cleansed keys, dates repaired to ISO, 23 columns |

`returns_blended.csv` columns: `return_id`, `tin`, `tax_period`,
`period_start`, `period_end`, `due_date`, `filing_date_clean`,
`sales_standard_rated`, `sales_zero_rated`, `sales_exempt`, `output_vat`,
`purchases_standard_rated`, `input_vat`, `net_vat_due`, `filing_channel`,
`return_status`, `legal_name`, `sector_code`, `entity_size`, `region`, `city`,
`registration_date`, `registry_status`.

Regional distribution matches the Intermediate checkpoints: Riyadh 1,385 ·
Eastern Province 694 · Makkah 1,022 · Qassim 305, across **13** regions.

---

## `monthly_extracts\` — the schema drift set

24 monthly VAT ledger files, **5,280 rows total**, in **three schema
generations**. This is the core dataset for Day 1 Modules 2 and 4.

| Generation | Files | Period | Columns | What changed |
|---|---|---|---|---|
| **A** | 12 | `2024-01` … `2024-12` | 9 | baseline |
| **B** | 6 | `2025-01` … `2025-06` | 10 | **adds** `payment_reference` |
| **C** | 6 | `2025-07` … `2025-12` | 10 | **renames** `net_vat_due` → `net_vat_payable` |

Row counts: A **2,562** · B **1,345** · C **1,373**.

Base columns: `ledger_id`, `tin`, `period`, `transaction_date`,
`transaction_type`, `gross_amount_sar`, `vat_amount_sar`, `net_vat_due`,
`source_system`.

**Why it is built this way**

A single Dynamic Input reads generation A and **skips** the other 12 files with
a warning, not an error. It returns **2,562** rows instead of 5,280 and the
workflow reports success. That silent 51% data loss is the module's whole point.

Generation C is the harder case: the column count is unchanged, so a
by-position union would align `net_vat_payable` against `net_vat_due` and look
perfectly healthy while mixing two different measures.

`payment_reference` is blank in **551** of the 2,718 generation-B and -C rows
(20.3%).

### `monthly_extracts\_control_table.csv`

24 rows: `period`, `file_name`, `schema_generation`, `column_count`,
`row_count`. Used to drive the batch macro and to verify the load. Excluded
from the `vat_ledger_*.csv` file specification on purpose — participants who
forget the wildcard will pick it up and get a schema error, which is a useful
five-second lesson.

---

## `taxpayer_group_structure.csv` — VAT group hierarchy

**293 rows**, one per parent/child link.

| Column | Notes |
|---|---|
| `child_tin` | Every value appears exactly once — no child has two parents |
| `parent_tin` | May itself be a child |
| `group_id` | 125 distinct values, including `VG-CYC-1` and `VG-CYC-2` |
| `relationship_type` | Wholly Owned / Majority Owned / VAT Group Member |
| `effective_from` | ISO date |

| Measure | Value |
|---|---|
| Distinct taxpayers (child or parent) | **416** |
| Roots — parents that are nobody's child | **123** |
| Resolvable to a root | **287** |
| Trapped in a cycle | **6** |
| Maximum depth | **5** |

Depth distribution of the resolvable set:
1 → **123** · 2 → **94** · 3 → **41** · 4 → **20** · 5 → **9**

**The two cycles are deliberate.** `VG-CYC-1` and `VG-CYC-2` are three-node
loops (A→B→C→A). Six taxpayers never terminate. An iterative macro without a
depth guard runs to its iteration cap and returns partial results with no error.

Rows are shuffled, so the hierarchy is not discoverable by reading the file in
order.

---

## `ubl_invoices\` — UBL 2.1 e-invoices

8 XML files modelled on ZATCA Fatoora standard and simplified tax invoices.

| Measure | Value |
|---|---|
| Files | **8** |
| Total invoice lines | **39** |
| Standard invoices (`InvoiceTypeCode name="0100000"`) | **3** |
| Simplified (`name="0200000"`) | **4** |
| Credit notes (type code `381`, negative amounts) | **1** |
| Total `LineExtensionAmount` | **2,994,701.85** SAR |
| Total line VAT | **419,772.82** SAR |
| Files containing Arabic item descriptions | **5** |

Namespaces present: default UBL Invoice-2, plus `cac:`, `cbc:` and `ext:`.

Structural features the labs depend on:

| Feature | Where | Why it is there |
|---|---|---|
| Namespace prefixes | throughout | Field names arrive as `[cbc:ID]` |
| Repeating `cac:InvoiceLine` | 1–6 per invoice | XML Parse numbers repeats; forces the Tokenize-to-rows pattern |
| VAT nested 3 levels down | `cac:InvoiceLine / cac:TaxTotal / cbc:TaxAmount` | Needs a second parse pass |
| Type code in an **attribute** | `cbc:InvoiceTypeCode name="…"` | XML Parse surfaces element values, not attributes — needs RegEx |
| Supplier and customer both carry `cbc:CompanyID` | `cac:PartyTaxScheme` | A greedy RegEx silently returns the customer's VAT number |
| `PIH` block | `cac:AdditionalDocumentReference` | Base64 hash of the previous invoice — the real chaining mechanism |
| Arabic item names | `cbc:Name` | Forces a UTF-8 code page |

### `ubl_invoices\_expected_totals.csv`

8 rows: `file_name`, `invoice_no`, `tin`, `invoice_type`, `lines`,
`line_extension_amount`, `tax_amount`, `payable_amount`. The answer key —
participants join their parsed result to this and every row must match.

---

## `api_samples\` — offline API responses

Every API lab works with no network access. These are the responses.

| File | Contents |
|---|---|
| `token_response.json` | OAuth2 client-credentials response: `access_token`, `token_type`, `expires_in` **3600**, `scope` |
| `taxpayer_lookup_page1.json` | 50 records, `meta.page` 1, `meta.next_page` 2 |
| `taxpayer_lookup_page2.json` | 50 records, `meta.next_page` 3 |
| `taxpayer_lookup_page3.json` | 50 records, `meta.next_page` **null** |
| `error_401.json` | `UNAUTHORIZED`, status 401 |
| `error_429.json` | `RATE_LIMITED`, status 429, `retry_after_seconds` **60** |
| `submission_request_template.json` | Target shape for the JSON Build lab |

Each lookup record nests three levels: `registration`, `classification` and
`address` objects, plus a top-level `vat_group` that is always `null`. After
flattening, **11 populated fields** per record; 150 records across the three
pages.

The token is a placeholder string, not a credential.

### `api_endpoints.csv`

Control table with both paths:

| Mode | Rows | Notes |
|---|---|---|
| `offline` | 3 | Relative paths to the sample files |
| `live` | 2 | `https://open.er-api.com/v6/latest/USD` and `/SAR` — public, unauthenticated, no key |

The live endpoint returns **SAR = 3.75**, which matches `exchange_rates.csv` in
the Intermediate pack. That agreement is the checkpoint.

---

## `arabic_headers_extract.csv` and `header_mapping_ar_en.csv`

| File | Rows | Notes |
|---|---|---|
| `arabic_headers_extract.csv` | **300** | 8 columns, all Arabic-named. UTF-8 with BOM |
| `header_mapping_ar_en.csv` | **8** | `source_header_ar`, `target_header_en` |

Arabic headers: `الرقم الضريبي`, `اسم المنشأة`, `المنطقة`, `المدينة`,
`حجم المنشأة`, `الحالة`, `تاريخ التسجيل`, `صافي ضريبة القيمة المضافة`.

Built for **Dynamic Rename** in *Take Field Names from Right Input Rows* mode.
Exactly one column (`net_vat_due`) is numeric after renaming, which is the
Dynamic Select by-type checkpoint.

---

## Which lab uses which file

| Lab | File(s) |
|---|---|
| D1 · 1.1 | `prebuilt\returns_blended.csv` |
| D1 · 2.1 | `monthly_extracts\vat_ledger_*.csv` |
| D1 · 2.2 | `arabic_headers_extract.csv`, `header_mapping_ar_en.csv` |
| D1 · 3.1 | `monthly_extracts\vat_ledger_2024-01.csv` (template), Intermediate `vat_returns_2025Q*.csv` |
| D1 · 4.1 | `monthly_extracts\`, `_control_table.csv` |
| D1 · 4.2 | `prebuilt\returns_blended.csv` |
| D2 · 5.1 | `taxpayer_group_structure.csv`, `prebuilt\` |
| D2 · 6.1 | `prebuilt\returns_blended.csv`, Intermediate `penalties_ledger_2025.csv` |
| D2 · 7.1 | `ubl_invoices\`, `_expected_totals.csv` |
| D2 · 7.2 | `api_samples\`, `api_endpoints.csv`, Intermediate `exchange_rates.csv` |
| D2 · 8, 9, 10 | all of the above |

---

## Dependency on the Intermediate pack

Three labs reference Intermediate files. Copy them into `<COURSE>\data\` or
adjust the paths:

| File | Used by |
|---|---|
| `vat_returns_2025Q1..Q4.csv` | D1 · 3.1 (testing the date macro) |
| `penalties_ledger_2025.csv` | D2 · 6.1 (ageing section of the app) |
| `exchange_rates.csv` | D2 · 7.2 Part E (live path cross-check) |

Everything else in the Advanced course is self-contained.
