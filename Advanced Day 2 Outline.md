# Alteryx Designer — Advanced

## Day 2: Iteration, Apps, Integration and Handover

**Audience:** Finance Department, Zakat, Tax and Customs Authority (ZATCA)
**Duration:** 6 hours 45 minutes (excluding breaks)
**Prerequisite:** Advanced Day 1, and the macro library you built:
`Repair Mixed Dates.yxmc`, `Load Monthly Extract.yxmc`, `Regional Brief.yxmc`.

---

## Where we are

| Module | Topic | Time |
|---|---|---|
| 5 | Iterative macros | 75 min |
| 6 | Analytic Apps | 90 min |
| 7 | External data: XML, JSON and APIs | 105 min |
| 8 | Reliability and error handling | 60 min |
| 9 | Operational handover | 45 min |
| 10 | Capstone | 30 min |

> ### Connectivity
>
> Module 7 is written so that **every lab works with no internet access**. The
> API responses ship as local sample files. Where a step can also be run against
> a live public endpoint, it is marked **Live path — optional**. Decide at the
> start of the module which you are doing; do not switch halfway.

---

# Module 5 — Iterative Macros

**Duration:** 75 minutes

## Lesson

A batch macro runs once per item on a list you already have. An **iterative
macro** runs when you *do not know how many passes you need* — because the
answer to pass N tells you whether there is a pass N+1.

Three problems in tax and finance work need this:

* **Hierarchies.** Which entity ultimately controls this taxpayer? You do not
  know how many levels up the chain goes until you walk it.
* **Convergence.** Allocate an overhead pool, recalculate, repeat until the
  residual is below a tolerance.
* **Consumption.** Apply payments to the oldest outstanding penalty, then the
  next, until the payment is exhausted.

### How it works

```
                  ┌──────────────────────────────┐
                  │                              │
  input  ──▶  Macro Input ──▶ [ work ] ──▶ Iteration Output ──┘
                                  │
                                  └──▶ Macro Output  ──▶ result
```

Rows sent to the **Iteration Output** come back round into the **Macro Input**
and go again. Rows sent to any other **Macro Output** leave.

The macro stops when either:

1. the Iteration Output is **empty** — nothing left to process, or
2. the **Maximum Number of Iterations** is reached.

Both matter. Condition 1 is your intended exit. Condition 2 is your safety belt,
and you need it because a cyclic input will otherwise run forever.

### Configuration lives in the Interface Designer

`Ctrl+Alt+D` → **Properties**:

| Setting | What it does |
|---|---|
| **Iteration Input** | Which Macro Input receives the loop |
| **Iteration Output** | Which Macro Output feeds it |
| **Maximum Number of Iterations** | Hard stop. Set it deliberately |
| **Output Mode** | How the emitted rows are combined across iterations |

> ### The cycle problem
>
> Real hierarchy data contains loops — A owns B, B owns C, C owns A — usually
> from a data entry error, occasionally from a genuine circular shareholding.
> An iterative macro on cyclic data does not error. It runs until it hits the
> iteration cap and then stops, quietly, having produced partial results.
>
> Two defences, and you want both:
>
> 1. A **depth counter** that routes any row past a sane threshold to a separate
>    "suspected cycle" output.
> 2. A **maximum iteration** setting a little above your real expected depth.
>
> The dataset in this lab contains two deliberate three-node cycles. Six
> taxpayers will never resolve. Your macro must say so rather than lose them.

## Tools introduced

* **Macro Input / Macro Output** in iterative mode
* **Interface Designer > Properties** — Iteration Input/Output, max iterations
* **Running Total**, **Multi-Row Formula** — the non-iterative alternatives,
  worth ruling out first

![](images/a2-m5-01.png)

*Screenshot — Interface Designer Properties tab for an iterative macro.*

## Activity 5.1 — Resolve the ultimate parent of every VAT group member

> ### Practice
>
> **Dataset:** `<COURSE>\data\taxpayer_group_structure.csv`
>
> The file holds one row per parent/child link: `child_tin`, `parent_tin`,
> `group_id`, `relationship_type`, `effective_from`. A child may itself be a
> parent. Chains run up to five levels deep.
>
> Your job: for every taxpayer in the file, find the **ultimate parent** (the
> entity with no parent of its own) and the **number of levels** to reach it.
>
> **Part A — understand the shape first**
>
> 1. New workflow: `<COURSE>\output\04_group_hierarchy.yxmd`.
> 2. **Input Data** → `taxpayer_group_structure.csv`. Run and note the row count.
> 3. Add a **Summarize** counting distinct `child_tin` and distinct `parent_tin`.
> 4. Add a **Join** on `parent_tin` = `child_tin` against the same file. The
>    **L** anchor gives you the parents that are nobody's child — the roots.
>    Count them.
>
>    > Stop here and ask the important question: could you solve this with a
>    > fixed number of Joins? Yes — five self-joins would do it *for this file*.
>    > It would break the day a sixth level appears, and nobody would notice.
>    > That is why we iterate.
>
> **Part B — build the iterative macro**
>
> 5. New workflow. Save as `<COURSE>\macros\Resolve Ultimate Parent.yxmc`.
> 6. **Workflow Configuration > Workflow**: set **Macro > Iterative Macro**.
> 7. Add a **Macro Input** named `Walk`. Give it template data with three
>    columns:
>
>    | origin_tin | current_tin | depth |
>    |---|---|---|
>    | 300000000000003 | 300000000000003 | 0 |
>
> 8. Add an **Input Data** tool inside the macro reading
>    `taxpayer_group_structure.csv`, followed by a **Select** keeping only
>    `child_tin` and `parent_tin`.
>
>    > Reading the edge list inside the macro means it is re-read on every
>    > iteration. At 293 rows that is free. On a large hierarchy, pass it in as a
>    > second, non-iterating Macro Input instead.
>
> 9. Add a **Join**:
>    - Left: the `Walk` stream, on `current_tin`
>    - Right: the edge list, on `child_tin`
> 10. On the **J** anchor (a parent exists — keep climbing), add a **Formula**:
>
>     ```
>     current_tin = [parent_tin]
>     ```
>     ```
>     depth = [depth] + 1
>     ```
>
> 11. Add a **Filter** after that Formula to catch cycles:
>
>     ```
>     [depth] <= 10
>     ```
>
>     > Ten is comfortably above the five levels this file actually contains, and
>     > low enough that a cycle is caught in seconds rather than after twenty
>     > wasted passes. Pick the threshold from your data, not from habit.
>
>     - **True** → **Select** keeping `origin_tin`, `current_tin`, `depth` →
>       **Macro Output** named `Iterate`
>     - **False** → **Macro Output** named `SuspectedCycle`
>
> 12. On the Join's **L** anchor (no parent — we have arrived), add a **Formula**
>     setting `ultimate_parent_tin = [current_tin]`, then a **Macro Output**
>     named `Resolved`.
>
> ![](images/a2-m5-02.png)
>
> *Screenshot — the iterative macro canvas with three Macro Outputs.*
>
> 13. `Ctrl+Alt+D` → **Properties**:
>     - **Iteration Input**: `Walk`
>     - **Iteration Output**: `Iterate`
>     - **Maximum Number of Iterations**: `25` — the safety belt, deliberately
>       above the `10` depth guard so the guard fires first
>
> **Part C — drive it**
>
> 14. Back in `04_group_hierarchy.yxmd`, take the edge list and build the seed
>     stream with a **Formula**:
>
>     ```
>     origin_tin  = [child_tin]
>     current_tin = [child_tin]
>     depth       = 0
>     ```
>
>     Add a **Select** keeping only those three columns.
> 15. Insert `Resolve Ultimate Parent.yxmc` and connect the seed stream.
> 16. Connect a **Browse** to each of the two non-iterating outputs.
> 17. Run.
>
> **Part D — read the answer**
>
> 18. On the `Resolved` output, add a **Summarize** grouped by `depth`, counting
>     rows.
> 19. Add a second **Summarize** counting distinct `ultimate_parent_tin`.
> 20. Look at the `SuspectedCycle` output. Trace one of those taxpayers through
>     the source file by hand and confirm the loop.
> 21. Join the resolved stream back to `prebuilt\registry_clean.csv` to attach
>     the ultimate parent's legal name, and to `prebuilt\returns_blended.csv` to
>     produce **net VAT due rolled up to the ultimate parent**. That figure —
>     group-level exposure rather than entity-level — is the reason the
>     hierarchy matters.

> ### Checkpoint 5.1
>
> | Measure | Expected |
> |---|---|
> | Rows in `taxpayer_group_structure.csv` | **293** |
> | Distinct taxpayers appearing (child or parent) | **416** |
> | Distinct `group_id` values | **125** |
> | Roots — parents that are nobody's child | **123** |
> | Rows on the `Resolved` output | **287** |
> | Rows on the `SuspectedCycle` output | **6** |
> | Maximum `depth` among resolved rows | **5** |
> | Iterations the macro actually runs | **11** — six productive, then five more while the cycle rows climb to the depth guard |
>
> Depth distribution on the `Resolved` output:
>
> | depth | taxpayers |
> |---|---|
> | 1 | 123 |
> | 2 | 94 |
> | 3 | 41 |
> | 4 | 20 |
> | 5 | 9 |
>
> **Now break it deliberately.** Set Maximum Number of Iterations to `3` and
> re-run. The macro completes without an error and returns **217** resolved rows
> instead of 287, with a maximum depth of 2 and **nothing** on the
> `SuspectedCycle` output. Seventy taxpayers vanished and nothing turned red.
>
> That is the failure mode. The iteration cap is a safety belt against runaway
> loops — it is not a termination condition, and when it is the thing that stops
> your macro you get silent, partial results. The depth-counter output exists so
> that the *guard* fires before the *cap* does.

## Discussion — five minutes

Batch or iterative? Decide for each:

1. Produce one PDF per region.
2. Apply a payment across a taxpayer's outstanding penalties, oldest first.
3. Call an API that returns 50 records per page, until the last page.
4. Recalculate an allocation until the residual is under 1 SAR.

*(1 batch · 2 iterative · 3 either, and we build both in Module 7 · 4 iterative)*

---

# Module 6 — Analytic Apps

**Duration:** 90 minutes

## Lesson

A macro packages a process for **another workflow**. An Analytic App packages a
process for **another person** — someone who will never open Designer.

They run an app, answer questions in a form, and get output. That is the whole
promise, and it is how a workflow stops being yours.

### The same three tools, a different destination

| | Macro | Analytic App |
|---|---|---|
| File type | `.yxmc` | `.yxwz` |
| Lives | inside another workflow | on its own |
| Interface shown | in the tool's configuration panel | in a run-time window |
| Built from | Interface tools + Action tools | the same |

Everything you learned about the Action tool yesterday applies unchanged. The
only new ideas are the interface controls you have not used, validation, and
what happens when the app finishes.

### The interface toolkit

| Tool | Returns | Use for |
|---|---|---|
| **Text Box** | string | free text, file name stems |
| **Numeric Up Down** | number | thresholds, limits |
| **Drop Down** | one value | period, mode |
| **List Box** | many values | regions, sectors |
| **Check Box** | true/false | include/exclude a section |
| **Radio Button** | one of a set | mutually exclusive modes |
| **Date** | date | reporting date, cut-off |
| **File Browse** | path | one input file |
| **Folder Browse** | path | source or destination folder |
| **Tree** | hierarchical selection | nested categories |
| **Condition** | routes actions | apply an action only when a test passes |
| **Error Message** | blocks the run | validation |

### Validation is not optional

An app you hand to a colleague will receive input you did not imagine: an empty
list box, a folder they cannot write to, a date in the future, a threshold of
`-1`. Every one of those should produce a clear message *before* the run starts,
not a stack of red tools three minutes in.

The **Error Message** tool is how. It takes an expression over interface values
and blocks the run with your text when the expression is true. Interface values
are referenced by their question number: `[#1]`, `[#2]`, and so on — the numbers
shown in the Interface Designer's Layout View.

### Debugging an app

Two things save hours:

* **Interface Designer > Test View** — renders the form inside the editor so you
  can check layout and defaults without running.
* **Debug** — in the app's run window, the *Debug* button generates a normal
  workflow with the user's answers already applied to every tool. This is the
  only reliable way to see what an Action tool actually did.

### Chained apps

**Interface Designer > Properties > On Success — Run Another Analytic App**
hands the output of one app to the next. Use it to split a long form into
stages, where stage 2's choices depend on stage 1's results.

## Activity 6.1 — Build the VAT Compliance Pack Generator

> ### Practice
>
> **Datasets:** `<COURSE>\data\prebuilt\returns_blended.csv`, the Intermediate
> `penalties_ledger_2025.csv`, and your macro library.
>
> You are building the thing a colleague in Finance runs on the last working day
> of each quarter, without asking you.
>
> **Part A — start from a working workflow**
>
> 1. Open the Intermediate compliance-brief workflow, or build a minimal
>    version: Input → Filter → Summarize → Table → Layout → Render.
> 2. **File > Save As** → `<COURSE>\output\VAT Compliance Pack.yxwz`.
> 3. Confirm **Workflow Configuration > Workflow > Analytic App**.
>
> **Part B — add the controls**
>
> Add these seven interface tools, each wired through an **Action** tool to the
> property it drives:
>
> | # | Control | Label | Drives |
> |---|---|---|---|
> | 1 | Folder Browse | `Source data folder` | the Input Data path |
> | 2 | Drop Down | `Tax period` | a Filter expression |
> | 3 | List Box | `Regions to include` | a second Filter expression |
> | 4 | Numeric Up Down | `Minimum net VAT (SAR)` | a third Filter expression |
> | 5 | Date | `Reporting date` | the penalty ageing Formula |
> | 6 | Check Box | `Include exception reports` | a Tool Container's *Disabled* property |
> | 7 | Folder Browse | `Output folder` | the Render and Output Data paths |
>
> Notes on the awkward ones:
>
> * **Drop Down (#2)** — configure the list manually as
>   `All`, `2025Q1`, `2025Q2`, `2025Q3`, `2025Q4`. Wire it with
>   **Update Value with Formula** so `All` produces a filter that passes
>   everything:
>
>   ```
>   IIF([#2] = "All", "1 = 1", "[tax_period] = '" + [#2] + "'")
>   ```
>
> * **List Box (#3)** — set it to read its values from a connected data stream
>   (the distinct region list), and set the output delimiter and quoting so the
>   result drops straight into an `IN (...)` expression:
>
>   ```
>   "[region] IN (" + [#3] + ")"
>   ```
>
> * **Check Box (#6)** — an Action tool can target a **Tool Container's**
>   `Disabled` property. This is the cleanest way to switch an entire section of
>   a workflow on and off from an app.
>
> ![](images/a2-m6-01.png)
>
> *Screenshot — the app canvas with seven interface tools wired through Action
> tools.*
>
> **Part C — validate the input**
>
> 4. Add **Error Message** tools:
>
>    | Expression | Message |
>    |---|---|
>    | `IsEmpty([#3])` | `Select at least one region.` |
>    | `[#4] < 0` | `Minimum net VAT cannot be negative.` |
>    | `[#5] > DateTimeToday()` | `Reporting date cannot be in the future.` |
>    | `[#1] = [#7]` | `Output folder must differ from the source folder.` |
>
> 5. Test each one by deliberately entering bad input.
>
> **Part D — lay it out**
>
> 6. `Ctrl+Alt+D` → **Layout View**:
>    - Group the controls into two sections: *Scope* (1–5) and *Output* (6–7).
>    - Add help text under any control whose meaning is not obvious.
>    - Set sensible defaults on every control. An app that opens with everything
>      blank reads as unfinished.
> 7. **Test View** — check the form. Fix the layout before you fix the logic.
> 8. **Properties** — set the app name, description and icon.
>
> ![](images/a2-m6-02.png)
>
> *Screenshot — Interface Designer Layout View with the controls grouped.*
>
> **Part E — run it as a user would**
>
> 9. Save. Close it. Re-open it — Designer now offers **Run as Analytic App**.
> 10. Fill the form and run.
> 11. Now click **Debug**. Read the generated workflow: every Action tool's
>     effect is baked in, so you can see exactly what your filter expressions
>     became.
>
>     > If a filter expression looks wrong in the debug workflow, the fault is
>     > in the Action tool, not in your logic. This is the single most useful
>     > diagnostic in app development.

> ### Checkpoint 6.1
>
> | Test | Expected |
> |---|---|
> | Period `All`, all 13 regions, threshold `0` | **4,350** rows into the report |
> | Period `2025Q4`, all regions | **1,083** rows |
> | Period `All`, region `Riyadh` only | **1,385** rows |
> | Period `All`, regions `Riyadh` + `Eastern Province` | **2,079** rows |
> | No region selected | run blocked with `Select at least one region.` |
> | Reporting date set to next year | run blocked |
> | `Include exception reports` unticked | the exception container is skipped |
> | Debug workflow | filter expressions visible and correct |

---

# Module 7 — External Data: XML, JSON and APIs

**Duration:** 105 minutes

## Lesson

Three formats, one principle: **get it into rows and columns as early as
possible, then use the tools you already know.**

### Why XML matters here specifically

ZATCA's e-invoicing programme (Fatoora) mandates **UBL 2.1 XML**. Standard tax
invoices are cleared with the Authority before issuance; simplified invoices are
reported within 24 hours. Each compliant invoice carries a cryptographic stamp
and a QR code encoding the seller's VAT number, the invoice date, the total, the
VAT amount and a hash of the invoice.

That means the finance team will, sooner or later, be handed a folder of UBL XML
and asked to reconcile it against something. This module is that task.

### Why UBL is awkward in Alteryx

Three properties fight the tools:

1. **Namespaces.** Element names arrive as `cbc:ID`, `cac:InvoiceLine`. Alteryx
   handles the colon, but you must bracket them in expressions: `[cbc:ID]`.
2. **Repeating siblings.** An invoice has many `cac:InvoiceLine` nodes. XML Parse
   turns repeats into numbered columns — `cac:InvoiceLine`, `cac:InvoiceLine2`,
   `cac:InvoiceLine3` — which is unworkable when the count varies.
3. **Depth.** The VAT amount for a line sits three levels down.

The pattern that beats all three:

```
Directory
  → read each file as raw text (one row per line)
  → Summarize / Concatenate   -> one row per file, whole document
  → XML Parse                 -> header fields
  → RegEx Tokenize to rows    -> one row per <cac:InvoiceLine> block
  → XML Parse                 -> line fields
  → XML Parse or RegEx        -> nested amounts
```

Tokenizing the repeating node into **rows** before parsing is the move that makes
this tractable. Remember it; it applies to any repeating XML structure.

## Tools introduced

* **XML Parse** *(Developer)* — parses a field containing XML. Options: *Return
  Child Values* (children become fields) or *Return Outer XML* (children stay as
  XML text for a second pass).
* **JSON Parse** *(Developer)* — flattens JSON into `JSON_Name` /
  `JSON_ValueString` / `JSON_ValueInt` / `JSON_ValueFloat`. Names arrive as
  dotted paths such as `data.0.registration.status`.
* **JSON Build** *(Developer)* — the inverse: builds a JSON string from
  name/value rows.
* **Download** *(Developer)* — issues an HTTP request. Configure the URL field,
  the method, headers, and payload. Returns `DownloadData` and
  `DownloadHeaders`.
* **Base64 Encode / Decode** *(Developer)* — for basic auth headers and for the
  embedded binary objects in UBL.
* **Text To Columns** and **Cross Tab** — the two tools that turn parsed
  name/value pairs back into a table.

![](images/a2-m7-01.png)

*Screenshot — the Developer category showing the Parse and Download tools.*

## Activity 7.1 — Parse UBL 2.1 e-invoices and reconcile

> ### Practice
>
> **Dataset:** `<COURSE>\data\ubl_invoices\` — 8 XML files
>
> **Part A — look at one first**
>
> 1. Open `INV-2025-004469.xml` in a text editor. Find:
>    - `cbc:ID` — the invoice number
>    - `cbc:UUID`
>    - `cbc:IssueDate` and `cbc:IssueTime`
>    - `cbc:InvoiceTypeCode` and its `name` attribute
>      (`0100000` = standard, `0200000` = simplified)
>    - the supplier's `cbc:CompanyID` inside `cac:PartyTaxScheme` — the VAT number
>    - the `PIH` block — the hash of the previous invoice, which is what chains
>      the sequence together
>    - one `cac:InvoiceLine`, and the `cbc:TaxAmount` nested inside its
>      `cac:TaxTotal`
>    - `cbc:PayableAmount` in `cac:LegalMonetaryTotal`
>
> **Part B — read the documents as text**
>
> 2. New workflow: `<COURSE>\output\05_ubl_parse.yxmd`.
> 3. Add a **Directory** tool on `<COURSE>\data\ubl_invoices\`, file
>    specification `*.xml`.
> 4. Add a **Dynamic Input** tool:
>    - Template: any one of the XML files, opened as **Comma Separated Value
>      (\*.csv)**
>    - **Delimiters**: `\0` — the escape for *no delimiter*, which gives you one
>      column containing the whole line
>    - **First Row Contains Field Names**: unticked
>    - **Field Length**: raise it to `100000`
>    - **Code Page**: UTF-8
>    - Read a list of data sources from `FullPath`, action *Change File/Table Name*
>
>    > All eight files share one schema — a single text column — so Dynamic Input
>    > is safe here. That is the exception, not the rule.
>
> 5. Add a **Summarize** tool:
>    - **Group By**: `FileName`
>    - **Concatenate**: `Field_1`, separator: leave empty
>
>    You now have one row per invoice holding the entire document.
>
> ![](images/a2-m7-02.png)
>
> *Screenshot — one row per file, the whole XML document in a single field.*
>
> **Part C — header level**
>
> 6. Add an **XML Parse** tool on the concatenated field, *Return Child Values*.
> 7. Add a **Select** keeping `[cbc:ID]`, `[cbc:UUID]`, `[cbc:IssueDate]`,
>    `[cbc:InvoiceTypeCode]`, and the file name. Rename them to something a
>    human can read.
> 8. The invoice type sits in an **attribute**, not an element value, so XML
>    Parse may not surface it. Pull it with a **Formula**:
>
>    ```
>    invoice_type_code =
>    REGEX_Replace([XmlDocument], ".*<cbc:InvoiceTypeCode name=""(\d+)"".*", "$1")
>    ```
>    ```
>    invoice_type =
>    IF [invoice_type_code] = "0100000" THEN "Standard"
>    ELSEIF [invoice_type_code] = "0200000" THEN "Simplified"
>    ELSE "Unknown" ENDIF
>    ```
>
> 9. Pull the supplier VAT number and the payable amount the same way:
>
>    ```
>    supplier_tin =
>    REGEX_Replace([XmlDocument], "[\s\S]*?<cac:PartyTaxScheme>\s*<cbc:CompanyID>(\d+)</cbc:CompanyID>[\s\S]*", "$1")
>    ```
>    ```
>    payable_amount =
>    ToNumber(REGEX_Replace([XmlDocument], "[\s\S]*<cbc:PayableAmount currencyID=""SAR"">([-0-9.]+)</cbc:PayableAmount>[\s\S]*", "$1"))
>    ```
>
>    > Note the lazy `[\s\S]*?` on the supplier expression and the greedy
>    > `[\s\S]*` on the payable one. The supplier appears before the customer, so
>    > you want the **first** match. `PayableAmount` appears once, so greedy is
>    > safe and simpler. Getting this backwards silently returns the customer's
>    > VAT number — check one against the source file by hand.
>
> **Part D — line level**
>
> 10. From the concatenated stream, add a **RegEx** tool:
>     - **Output Method**: **Tokenize**
>     - **Split to**: **Rows**
>     - Expression:
>
>       ```
>       <cac:InvoiceLine>[\s\S]*?</cac:InvoiceLine>
>       ```
>
> 11. Add an **XML Parse** on the tokenized column, *Return Child Values*.
> 12. The line's VAT amount is nested inside `cac:TaxTotal`. Either add a second
>     **XML Parse** on that column, or pull it with a Formula:
>
>     ```
>     line_vat = ToNumber(REGEX_Replace([cac:TaxTotal], "[\s\S]*?<cbc:TaxAmount[^>]*>([-0-9.]+)</cbc:TaxAmount>[\s\S]*", "$1"))
>     ```
>
> 13. Add a **Select** and cast `cbc:LineExtensionAmount` and `line_vat` to
>     **Fixed Decimal 19.2**.
>
> **Part E — reconcile**
>
> 14. **Summarize** the line stream: Group By file name, Sum
>     `cbc:LineExtensionAmount`, Sum `line_vat`, Count rows.
> 15. **Join** that to the header stream on file name.
> 16. Add a **Formula**:
>
>     ```
>     reconciliation_diff = [payable_amount] - ([sum_line_extension] + [sum_line_vat])
>     ```
>
> 17. Add a **Test** tool: *Error if Expression is True* on
>     `Abs([reconciliation_diff]) > 0.02`.
> 18. Finally, **Join** your result to
>     `<COURSE>\data\ubl_invoices\_expected_totals.csv` and confirm every figure
>     matches.

> ### Checkpoint 7.1
>
> | Measure | Expected |
> |---|---|
> | XML files read | **8** |
> | Rows after Summarize/Concatenate | **8** |
> | Invoice line rows after Tokenize | **39** |
> | Total line extension amount | **2,994,701.85** SAR |
> | Total line VAT | **419,772.82** SAR |
> | Standard invoices | **3** |
> | Simplified invoices | **4** |
> | Credit notes | **1** (negative amounts throughout) |
> | Invoices failing reconciliation | **0** |
> | Files containing Arabic item descriptions | **5** |
>
> Per-invoice figures are in `_expected_totals.csv`. Every row must match.

## Activity 7.2 — JSON, pagination and authentication

> ### Practice
>
> **Datasets:** `<COURSE>\data\api_samples\` and `<COURSE>\data\api_endpoints.csv`
>
> **Part A — flatten one JSON response**
>
> 1. New workflow: `<COURSE>\output\06_api_integration.yxmd`.
> 2. **Input Data** → `api_samples\taxpayer_lookup_page1.json`. Alteryx parses it
>    for you into `JSON_Name` and `JSON_ValueString`. Browse it.
>
>    > Look at the `JSON_Name` values: `data.0.tin`,
>    > `data.0.registration.status`, `meta.total_pages`. The dotted path *is* the
>    > structure. Everything that follows is about turning that path back into
>    > columns.
>
> 3. Add a **Filter** to keep only the record rows:
>
>    ```
>    StartsWith([JSON_Name], "data.")
>    ```
>
> 4. Add a **Text To Columns** on `JSON_Name`:
>    - Delimiter: `.`
>    - Split to **Columns**, number of columns: **4**
>    - Root name: `part`
> 5. Add a **Formula** building a clean field name from the remaining parts:
>
>    ```
>    field_name = IF IsEmpty([part4]) THEN [part3] ELSE [part3] + "_" + [part4] ENDIF
>    ```
>
>    `part2` now holds the record index.
> 6. Add a **Cross Tab**:
>    - **Group By**: `part2` (the record index)
>    - **Change Column Headers**: `field_name`
>    - **Values**: `JSON_ValueString`
>    - **Method**: *Concatenate* (each cell has exactly one value)
> 7. Run. You have 50 taxpayers as a proper table.
>
> ![](images/a2-m7-03.png)
>
> *Screenshot — JSON name/value pairs cross-tabbed back into records.*
>
> **Part B — pagination with a batch macro**
>
> 8. Look at `meta` in each sample file: `page`, `per_page`, `total_records`,
>    `total_pages`, `next_page`. Page 3 has `next_page: null`.
> 9. Build a batch macro, `<COURSE>\macros\Fetch Taxpayer Page.yxmc`:
>    - **Control Parameter** labelled `Page`
>    - **Input Data** placeholder on `taxpayer_lookup_page1.json`
>    - **Action** tool updating the file path with **Update Value with Formula**:
>
>      ```
>      "<COURSE>\data\api_samples\taxpayer_lookup_page" + ToString([#1]) + ".json"
>      ```
>
>    - The Part A parsing chain
>    - A **Macro Output**, output mode *Auto Configure by Name*
> 10. In the calling workflow, use a **Text Input** with pages 1, 2, 3 — or,
>     better, read page 1 first, take `meta.total_pages`, and use **Generate
>     Rows** to build the page list dynamically.
> 11. Run.
>
>     > Building the page list from `total_pages` rather than hard-coding `1,2,3`
>     > is the difference between a demo and something that still works when the
>     > registry grows.
>
> **Part C — authentication, offline**
>
> 12. **Input Data** → `api_samples\token_response.json`. Parse out
>     `access_token`, `token_type` and `expires_in`.
> 13. Add a **Formula** building the header value you would send:
>
>     ```
>     auth_header = [token_type] + " " + [access_token]
>     ```
>
> 14. Look at `error_401.json` and `error_429.json`. Add a **Formula** that
>     inspects a response and classifies it:
>
>     ```
>     response_status =
>     IF Contains([DownloadData], "\"error\"") THEN "Error" ELSE "OK" ENDIF
>     ```
>
>     and a **Filter** routing errors to an exception output. Note
>     `retry_after_seconds` in the 429 sample — a real integration reads it.
>
>     > ### Never hard-code a secret
>     >
>     > Client IDs, secrets and tokens do not belong in a workflow. Three
>     > acceptable options, best first:
>     >
>     > 1. **Data Connection Manager (DCM)** — credentials stored outside the
>     >    workflow, referenced by alias.
>     > 2. A config file outside the repository, read by an Input Data tool.
>     > 3. An environment variable read at run time.
>     >
>     > A workflow containing a live secret cannot be shared, cannot be put in
>     > version control, and cannot be handed over. That is three of the four
>     > things this course is about.
>
> **Part D — build a request body**
>
> 15. Open `api_samples\submission_request_template.json` to see the target
>     shape.
> 16. Take a small slice of `returns_blended.csv` — say 20 rows — and produce
>     `JSON_Name` / `JSON_ValueString` pairs matching that shape, using a
>     **Transpose** followed by a **Formula** that builds the dotted path:
>
>     ```
>     JSON_Name = "submission.records." + ToString([RecordID] - 1) + "." + [Name]
>     ```
>
> 17. Add a **JSON Build** tool and Browse the result. Compare it against the
>     template.
>
> **Part E — Live path (optional)**
>
> > Run this section only if the training machines have outbound internet access.
> > The endpoint is public, unauthenticated and free.
>
> 18. Add a **Text Input** with one column `url` and one row:
>
>     ```
>     https://open.er-api.com/v6/latest/USD
>     ```
>
> 19. Add a **Download** tool:
>     - **URL field**: `url`
>     - **Output**: to a **String** field
>     - **HTTP Action**: `GET`
> 20. Add a **JSON Parse** on `DownloadData`.
> 21. Filter to `rates.SAR` and confirm the value.
> 22. Join it to the Intermediate `exchange_rates.csv` and confirm the two agree.
>
>     > This is the whole Download tool in four steps. Everything harder about
>     > real APIs — auth, pagination, retries, error handling — is what Parts B
>     > to D covered, and none of it needed a network.

> ### Checkpoint 7.2
>
> | Measure | Expected |
> |---|---|
> | Records in `taxpayer_lookup_page1.json` | **50** |
> | `meta.total_pages` | **3** |
> | `meta.next_page` on page 3 | **null** |
> | Records after the batch macro runs all pages | **150** |
> | Columns after Cross Tab | **12** — the record index plus 11 populated fields |
> | `vat_group` | null in every record; may or may not appear as a column depending on your Designer version |
> | `expires_in` in the token response | **3600** |
> | `retry_after_seconds` in `error_429.json` | **60** |
> | **Live path:** `rates.SAR` from `open.er-api.com` | **3.75**, matching `exchange_rates.csv` |

---

# Module 8 — Reliability and Error Handling

**Duration:** 60 minutes

## Lesson

Yesterday's macros and today's app are only useful if they behave predictably
when something goes wrong. Three categories, three different responses:

| Category | Example | Response |
|---|---|---|
| **Expected exception** | A taxpayer has no registry record | Route it to an exception output. Not an error |
| **Assertable failure** | Row count below floor, unconverted dates remain | **Test** tool. Stop the run |
| **Unexpected failure** | Network down, file locked, disk full | Fail cleanly, log it, leave prior output intact |

The first is design. The second you met in the Intermediate course. The third is
what this module adds.

### Fail cleanly

The default failure mode of a workflow that writes a file is the worst one: it
truncates the existing output, then errors halfway through writing the
replacement. The previous good file is gone and the new one is incomplete.

Two patterns fix it:

1. **Write, then promote.** Write to a temporary name, and only rename it to the
   real name after the workflow has succeeded. Use an **Events** action
   (Workflow Configuration > Events > *After Run*, *Run Command*) conditioned on
   success.
2. **Version the output.** Include a run timestamp in the file name and keep the
   last N. Nothing is ever overwritten, and rollback is a copy.

### The Runtime settings that matter for reliability

* **Cancel Running Workflow on Error** — stop at the first error rather than
  continuing with partial data.
* **Disable All Tools that Write Output** — a safe rehearsal mode. Essential
  when testing someone else's workflow.
* **Enable Performance Profiling** — leave it off in production.

### Logging

**Options > User Settings > Edit User Settings > Advanced** sets a logging
directory. Every run then writes a log file you can read after the fact. On a
scheduled workflow this is the only evidence you will have.

Complement it with a **run manifest**: a small output your workflow always
writes, holding the run timestamp, the input row counts, the output row counts
and the assertion results. Two lines of Summarize, and it turns "did it run
correctly last night?" from an investigation into a lookup.

## Tools introduced

* **Message** *(Developer)* — writes Message, Warning or Error into the Results
  window, conditionally.
* **Test** *(Developer)* — met in the Intermediate course; now used inside
  macros.
* **Detour** / **Detour End** *(Developer)* — route a stream down one of two
  paths, driven by an interface control.
* **Block Until Done** *(Developer)* — enforce ordering when a workflow writes a
  file and reads it back.
* **Run Command** *(Developer)* — execute a command line before or after a
  stage. The tool behind the write-then-promote pattern.
* **Workflow Configuration > Events** — run a command or send an email before or
  after the run, optionally only on error.

![](images/a2-m8-01.png)

*Screenshot — Workflow Configuration, Events tab.*

## Activity 8.1 — Harden the pack generator

> ### Practice
>
> Work in `<COURSE>\output\VAT Compliance Pack.yxwz`.
>
> **Part A — an exception path that is not an error**
>
> 1. Where the app joins returns to the registry, connect the **L** anchor to a
>    **Message** tool:
>    - Message type: **Warning**
>    - Expression: `"Unmatched filings: " + ToString([Count]) + " - written to exceptions."`
> 2. Route it to an Output Data tool writing an exceptions file. The run
>    continues; the operator is told.
>
> **Part B — assertions that stop the run**
>
> 3. Add three **Test** tools:
>
>    | Test | Expression | Message |
>    |---|---|---|
>    | Volume floor | `[Count] < 4000` | `Input volume below expected - check the source folder.` |
>    | No unconverted dates | *Error if Rows Not Empty* on the null-date stream | `Unconverted dates found - a new format has appeared.` |
>    | Reconciliation | `Abs([diff]) > 0.02` | `Regional totals do not reconcile to the grand total.` |
>
> **Part C — write, then promote**
>
> 4. Change the Render and Output Data tools to write to a `_staging`
>    sub-folder.
> 5. Add a **Run Command** tool, or a **Workflow Configuration > Events >
>    After Run** command, that moves the staged files into the output folder.
>    On Windows:
>
>    ```
>    cmd /c move /Y "<OUTPUT>\_staging\*.*" "<OUTPUT>\"
>    ```
>
> 6. Deliberately break a Test tool and confirm that the previous good output is
>    still intact in the output folder.
>
> **Part D — a run manifest**
>
> 7. Build a small stream that always writes one row per run:
>
>    | Field | Source |
>    |---|---|
>    | `run_timestamp` | `DateTimeNow()` |
>    | `tax_period` | interface value `[#2]` |
>    | `regions_selected` | interface value `[#3]` |
>    | `input_rows` | Count Records on the input |
>    | `output_rows` | Count Records on the final stream |
>    | `exceptions` | Count Records on the exception stream |
>    | `assertions_passed` | a constant, reached only if no Test fired |
>
> 8. Append it to `<COURSE>\output\run_manifest.csv` — set the Output Data tool's
>    output option to **Append to Existing File**.
> 9. Run the app three times with different parameters and read the manifest.
>
> ![](images/a2-m8-02.png)
>
> *Screenshot — three runs recorded in `run_manifest.csv`.*
>
> **Part E — rehearse safely**
>
> 10. Tick **Workflow Configuration > Workflow > Disable All Tools that Write
>     Output** and run. Confirm nothing is written and the logic still executes.
>     This is how you test a colleague's workflow without damaging their outputs.

> ### Checkpoint 8.1
>
> | Test | Expected |
> |---|---|
> | Unmatched filings | a Warning in the Results window, run completes |
> | Source folder pointed somewhere empty | volume Test fires, run stops |
> | Previous output after a failed run | **unchanged** |
> | `run_manifest.csv` after three runs | **3** rows plus a header |
> | With write-output disabled | no files written, no errors |

---

# Module 9 — Operational Handover

**Duration:** 45 minutes

## Lesson

Handover is not documentation. It is the set of properties that let somebody
else run, change and trust your work without you in the room.

### The five questions a recipient will ask

1. **Where does the data come from?** → Workflow Dependencies, relative paths
2. **What does it produce, and how do I know it is right?** → Test tools, run
   manifest, Meta Info
3. **What do I need installed?** → macro library, `.yxi` packages, tool versions
4. **What credentials does it need, and where are they?** → DCM aliases, never
   embedded
5. **How do I run it on a schedule?** → Server, or an agreed manual procedure

Answer all five in writing and the handover takes an hour. Answer none and it
takes a quarter.

### Packaging

| Artefact | Format | Notes |
|---|---|---|
| Workflow + assets | `.yxzp` | Options > Export Workflow. Tick the assets |
| Macro for a team | `.yxi` | The installer format from Day 1 Module 3 |
| Macro for yourself | `.yxmc` in a registered folder | Options > User Settings > Macros |
| Analytic App | `.yxwz` | Ships with its assets like any workflow |

### Dependencies and paths

**Options > Advanced Options > Workflow Dependencies** lists every file and
connection. The **All Relative** button converts absolute paths in bulk. Rules
that hold up:

* Data that travels with the workflow → **relative**
* Shared network data → **UNC path**, never a mapped drive letter
* Macros → a **registered folder** or a `.yxi`, never a relative path into
  somebody's Documents folder

### Credentials

Never embed a password, token or connection string in a workflow. Use the
**Data Connection Manager** so the workflow references an alias and the
credential is resolved at run time from the user's or the Server's vault.
A workflow with an embedded secret cannot be shared, versioned or handed over.

### Naming and versioning

Agree a convention and hold to it. One that works:

```
<domain>_<stage>_<subject>_v<major>.<minor>.yxmd
vat_ingest_monthly_extracts_v1.2.yxmd
vat_publish_compliance_pack_v2.0.yxwz
```

Put the version and change note in **Meta Info** as well as the file name, so it
survives a rename.

### Alteryx Server — concepts

*This course is Designer-only. What follows is orientation so you can hold a
sensible conversation with whoever owns the platform.*

* **Publishing** — a workflow is uploaded to the Gallery and runs on a Server
  **worker**, not on your machine. Everything it touches must be reachable
  *from the Server*, which is where relative paths and mapped drives fail.
* **Collections** — how access is granted to groups.
* **Schedules** — when a workflow runs unattended. This is when your run
  manifest and log directory stop being optional.
* **Workers and queues** — concurrency limits. A workflow that takes 40 minutes
  and runs hourly is a capacity problem, not a workflow problem.
* **Server credentials** — the account the workflow runs as, which is rarely the
  account that built it. Most first-deployment failures are permission failures.

Three questions to ask your platform owner before you promise anyone a
scheduled run:

1. Which account will the workflow run as, and what can it read and write?
2. Are our macro packages installed on the workers?
3. What happens to the schedule when the workflow errors — retry, alert, or
   silence?

## Activity 9.1 — Package and cross-install

> ### Practice
>
> 1. Open **Options > Advanced Options > Workflow Dependencies** on your app.
>    Review every path. Click **All Relative** where the data travels with the
>    workflow. Note anything that must stay absolute and why.
> 2. Fill in **Workflow Configuration > Meta Info** — name, description, author,
>    version, and a one-line change note.
> 3. Confirm every container is titled and every non-obvious decision has a
>    Comment.
> 4. Delete every Browse tool.
> 5. Package your macro library as a single `.yxi` containing all four macros:
>
>    ```
>    ZATCA_VAT_Tools\
>        Config.xml
>        icon.png
>        RepairMixedDates\
>        LoadMonthlyExtract\
>        RegionalBrief\
>        ResolveUltimateParent\
>    ```
>
>    Compress the **contents**, rename to `.yxi`.
> 6. **Options > Export Workflow** on the app. Tick the assets. Save
>    `<COURSE>\output\zatca_vat_pack_advanced.yxzp`.
> 7. Write a one-page handover note answering the five questions above.
> 8. **Swap with a colleague.** Install their `.yxi`, open their `.yxzp`, and run
>    it without asking them anything.
> 9. Write down every question you had to ask. That list is their documentation
>    gap, and it is the most valuable feedback in this course.

> ### Checkpoint 9.1
>
> | Item | Expected |
> |---|---|
> | Absolute paths remaining | only deliberate ones, each explained |
> | Meta Info | complete |
> | `.yxi` installs on a colleague's machine | yes, all four macros appear |
> | Colleague runs the app unaided | yes |
> | Questions they had to ask | **zero** is the target; note whatever you get |

---

# Module 10 — Capstone

**Duration:** 30 minutes in class; complete afterwards

## The brief

> The Finance Department wants the **2025 VAT Compliance and Collections Pack**
> to run unattended every quarter, from a form, with no analyst involvement.
> Build and hand over that solution.

### Required artefacts

1. **A macro library**, packaged as one `.yxi`, containing at minimum:
   - `Repair Mixed Dates` (standard)
   - `Load Monthly Extract` (batch, schema-proof)
   - `Resolve Ultimate Parent` (iterative)
2. **An Analytic App** that produces the pack, with validated inputs.
3. **A run manifest** appended on every execution.
4. **A handover note** answering the five questions from Module 9.
5. **A `.yxzp`** that another person can open and run.

### Acceptance criteria

| # | Criterion |
|---|---|
| 1 | Every source folder is read dynamically; no file name is hard-coded |
| 2 | A new monthly extract with a fourth schema does not break the load |
| 3 | Group-level exposure is rolled up to the ultimate parent, with cycles reported separately |
| 4 | Every user input is validated before the run starts |
| 5 | At least three Test tools guard the result |
| 6 | No credential appears anywhere in the workflow |
| 7 | A failed run leaves the previous output intact |
| 8 | The run manifest records inputs, outputs, exceptions and assertions |
| 9 | A colleague installs, runs and understands it without asking a question |

### Prove criterion 2

Copy `vat_ledger_2025-12.csv`, rename it `vat_ledger_2026-01.csv`, and add a
column that does not exist anywhere else. Run your loader. It must pick the file
up, carry the new column as nulls for every earlier month, and not skip
anything. If it skips, you built option 1 from Day 1 Module 2, not option 3.

---

# Course Wrap-Up

## What you can now do

* Baseline a workflow's performance and know which tool to move
* Choose AMP deliberately, and recognise the order-dependence it exposes
* Build workflows that survive new files, new columns and renamed columns
* Decide correctly between a standard, batch and iterative macro
* Package a macro library as an installable `.yxi`
* Build an Analytic App a non-analyst can run, with real validation
* Parse UBL 2.1 XML and reconcile it
* Flatten JSON, paginate an API, and handle auth without embedding a secret
* Make a workflow fail cleanly and prove what it did
* Hand the whole thing over

## The five habits

1. **Measure before you optimise.**
2. **Assert your row counts.** "Skipped" is not an error message, it is a
   defect report.
3. **One job per macro.** If the callers would not all want the same change,
   it is a pattern, not a tool.
4. **Validate every input at the boundary**, before the run starts.
5. **A workflow you cannot hand over is a workflow you own forever.**

## Where to go next

* **Alteryx Community — Weekly Challenges**, Expert and Advanced tags
* **Alteryx Designer Advanced certification** — the natural checkpoint after
  this course
* **The Python and R tools**, when a problem genuinely does not fit the toolset
* **Alteryx Server**, once the platform conversation from Module 9 has happened

---

*End of Advanced Day 2.*
