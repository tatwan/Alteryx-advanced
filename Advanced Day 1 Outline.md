# Alteryx Designer — Advanced

## Day 1: Architecture, Dynamic Design and Macros

**Audience:** Finance Department, Zakat, Tax and Customs Authority (ZATCA)
**Duration:** 6 hours (excluding breaks)
**Prerequisite:** Intermediate cohort, or equivalent working experience with
Join, Union, Summarize, Multi-Row Formula, Transpose, Cross Tab and the
Reporting tools.

---

## What changes at this level

The Intermediate course asked *"is this workflow correct?"*

This course asks three harder questions:

| Question | What it demands |
|---|---|
| Will it still be correct when the input changes? | Dynamic and schema-aware design |
| Can somebody else use it without opening it? | Macros and Analytic Apps |
| What happens when it fails at 02:00 on a Friday? | Error paths, logging, handover |

You already own a working VAT compliance workflow. Over the next two days you
turn it into a **solution**: a small macro library, a parameterised app, an
integration path, and a package another team can install.

### How to use this handout

Same shape as the Intermediate handout: **Lesson → Tools introduced →
Activity → Checkpoint**. The Checkpoints carry exact numbers. If yours differs,
stop and ask.

### Before you start

1. Copy the course folder locally. `<COURSE>` means your own path, for example
   `C:\ZATCA_Alteryx_Advanced`.
2. Confirm you can see:
   - `<COURSE>\data\` — the Advanced data pack
   - `<COURSE>\data\prebuilt\` — Intermediate outputs, in case yours are missing
   - `<COURSE>\macros\` — create this now; your macro library lives here
   - `<COURSE>\output\` — create this now
3. Register your macro folder so macros appear in the tool palette:
   **Options > User Settings > Edit User Settings > Macros tab > add
   `<COURSE>\macros`**. Do this before Module 3.

> **If you did not attend the Intermediate cohort**, or your outputs are not to
> hand, use `data\prebuilt\registry_clean.csv` (1,200 rows) and
> `data\prebuilt\returns_blended.csv` (4,350 rows). They are the correct
> Intermediate results, already cleansed and joined.

### The data pack

| File / folder | Contents | Used in |
|---|---|---|
| `monthly_extracts\` | 24 monthly VAT ledger files, **three different schemas** | Module 2, 4 |
| `monthly_extracts\_control_table.csv` | Period, file name, schema generation, row count | Module 4 |
| `taxpayer_group_structure.csv` | VAT group parent/child links, incl. two cycles | Day 2, Module 5 |
| `arabic_headers_extract.csv` | Extract with Arabic column headers | Module 2 |
| `header_mapping_ar_en.csv` | Arabic → English header mapping | Module 2 |
| `ubl_invoices\` | 8 UBL 2.1 XML e-invoices | Day 2, Module 7 |
| `api_samples\` | Token, paginated and error JSON responses | Day 2, Module 7 |
| `api_endpoints.csv` | Endpoint control table, offline and live | Day 2, Module 7 |
| `prebuilt\` | Intermediate outputs | throughout |

Field-level detail is in `<COURSE>\data\README.md`.

---

# Module 1 — Architecture and Performance Baselining

**Duration:** 75 minutes

## Lesson

### Layered workflow architecture

A workflow that does everything in one canvas is fine at 5,000 rows and
unmaintainable at 5 million. The structure that scales is the same one every
data platform converges on:

```
INGEST     read, nothing else. No logic. Land raw.
CONFORM    types, names, keys, dates. One shape, one vocabulary.
ANALYSE    joins, aggregations, business rules.
PUBLISH    outputs, reports, notifications.
```

Each layer writes a `.yxdb` and the next layer reads it. That costs disk and
buys you four things: you can re-run one layer without the others, you can cache
expensive stages, you can test a layer in isolation, and a colleague can find
where a number came from.

For very large or slow sources, add a fifth idea: **stage once, read many.**
Reading a 200 MB CSV four times in one workflow is four parses. Reading it once
into `.yxdb` and reading that four times is one parse and three cheap loads.

### The two engines

Alteryx ships two execution engines:

| | Original (E1) | AMP (E2) |
|---|---|---|
| Threading | Largely single-threaded per tool | Multi-threaded, splits data into packets |
| Best for | Small data, tight loops, macros with many iterations | Large data, wide joins, heavy sorts |
| Record order | Predictable | **Not guaranteed** unless you sort |
| Enabled | Workflow Configuration > Runtime > *Use AMP Engine* | same checkbox |

AMP is not a free upgrade. It carries start-up overhead, so on small data it can
be *slower*, and because it does not guarantee record order, any workflow that
silently depended on incoming order — a Multi-Row Formula without a Sort, a
Sample without a Sort — can change its answer. That is not an AMP bug; it is a
latent defect AMP exposes.

> **The rule:** switch AMP on deliberately, measure, and re-check any
> order-dependent tool. Never switch it on across a folder of workflows because
> somebody said it was faster.

### Measure before you optimise

Three instruments, all in Workflow Configuration:

* **Runtime > Enable Performance Profiling** — after the run, the Messages pane
  reports the percentage of total run time spent in each tool. This is the only
  honest way to find your bottleneck.
* **Runtime > Record Limit for Each Input** — cap every input while you build.
  Set it to 1,000, build the logic, then clear it. Remember to clear it.
* **Right-click a tool > Cache and Run Workflow** — runs up to that tool and
  holds the result in memory. Every later run starts from the cache. Editing
  anything upstream invalidates it, which is exactly what you want.

### Cheap wins, in order of payoff

1. **Select early.** Drop columns you will not use in the first Select tool.
   Every downstream tool then carries less.
2. **Filter early.** Same argument.
3. **Sort once.** Sorting is expensive. If two tools need the same order, sort
   once and keep it — do not let a Join re-sort behind your back.
4. **Avoid Browse tools in production.** Each one writes the entire stream to a
   temporary file.
5. **Prefer `.yxdb` for intermediate storage.** No parsing, no type guessing,
   compressed.
6. **Watch Auto Field.** It reads every record before it emits anything. On a
   large file it is a full extra pass.

## Tools introduced

* **Generate Rows** *(Preparation)* — creates rows from an initial expression, a
  condition and a loop expression. Used here to manufacture test volume.
* **Count Records** *(Transform)* — a single-row count, cheaply.
* **Field Info** *(Developer)* — emits a stream's *metadata* as data: field
  name, type, size, source. The foundation of metadata-driven design.
* **Cache Dataset** — persists a stream so later runs skip the work.

![](images/a1-m1-01.png)

*Screenshot — Workflow Configuration, Runtime tab, showing the AMP Engine and
Performance Profiling checkboxes.*

## Activity 1.1 — Manufacture volume, then measure it

> ### Practice
>
> **Dataset:** `<COURSE>\data\prebuilt\returns_blended.csv`, and the
> Intermediate `einvoice_lines_2025.csv` if you have it to hand.
>
> You cannot learn performance tuning on 4,350 rows. First build something big.
>
> **Part A — build a large test file**
>
> 1. New workflow: `<COURSE>\output\01_performance_lab.yxmd`.
> 2. **Input Data** → `returns_blended.csv`.
> 3. Add a **Generate Rows** tool:
>    - **Create New Field**: `replica`, type `Int16`
>    - **Initialization Expression**: `1`
>    - **Condition Expression**: `[replica] <= 400`
>    - **Loop Expression**: `[replica] + 1`
> 4. Add a **Formula** tool so the replicas are not identical:
>
>    ```
>    net_vat_due = [net_vat_due] * (0.85 + ([replica] % 30) / 100)
>    ```
>    ```
>    return_id = [return_id] + "-R" + ToString([replica])
>    ```
>
> 5. Add a **Count Records** tool and a **Browse**. Run.
>
>    > Expect roughly 1.74 million rows. If your machine struggles, drop the
>    > condition to `<= 200`. Note the number you used — every measurement below
>    > is relative to it, not absolute.
>
> 6. Add two **Output Data** tools writing the same stream to:
>    - `<COURSE>\output\big_returns.csv`
>    - `<COURSE>\output\big_returns.yxdb`
> 7. Run, then compare the two file sizes in Windows Explorer.
>
> ![](images/a1-m1-02.png)
>
> *Screenshot — Generate Rows configuration and the resulting record count.*
>
> **Part B — CSV against YXDB**
>
> 8. Start a second workflow. Add an **Input Data** reading `big_returns.csv`,
>    then a **Count Records**, then a **Browse**. Run and note the elapsed time
>    shown at the bottom of the Results window.
> 9. Change the input to `big_returns.yxdb`. Run again. Note the time.
>
> **Part C — find the bottleneck honestly**
>
> 10. Build this chain on the `.yxdb` input, in this deliberately poor order:
>
>     ```
>     Input -> Sort (region, tax_period) -> Formula -> Select (drop 12 columns)
>           -> Summarize (group by region, sum net_vat_due)
>     ```
>
> 11. Tick **Workflow Configuration > Runtime > Enable Performance Profiling**.
>     Run. Open the **Messages** pane and read the per-tool percentages.
> 12. Now reorder to `Input -> Select -> Formula -> Sort -> Summarize` and run
>     again. Compare the profile.
>
>     > The Select tool costs almost nothing and makes everything after it
>     > cheaper. Moving it from fourth to first is the single highest-value edit
>     > most workflows need.
>
> **Part D — AMP**
>
> 13. Tick **Use AMP Engine** and run the reordered workflow. Note the time.
> 14. Untick it and run again. Which is faster on your machine, at your row
>     count?
> 15. Now add a **Multi-Row Formula** *without* a preceding Sort, grouped by
>     `region`, producing a running total. Run it twice under AMP and compare the
>     first twenty rows.
>
>     > If the results differ between runs, you have just found the class of
>     > defect AMP exposes. Add the Sort and confirm it stabilises.

> ### Checkpoint 1.1
>
> Times vary by machine — the *ratios* are the checkpoint, not the seconds.
>
> | Measure | Expected |
> |---|---|
> | Rows generated at `<= 400` | **1,740,000** |
> | `big_returns.yxdb` size vs `big_returns.csv` | yxdb substantially smaller |
> | `.yxdb` read time vs `.csv` read time | yxdb noticeably faster |
> | Highest-cost tool in the poor ordering | the **Sort** |
> | Effect of moving Select before Sort | Sort's share of run time falls |
> | Multi-Row Formula under AMP with no Sort | results not reproducible |
>
> Write your four timings on the whiteboard next to everyone else's. The spread
> across machines is itself worth discussing.

## Discussion — five minutes

Where in your real ZATCA workflows does a large file get read more than once?
That is your first `.yxdb` staging candidate.

---

# Module 2 — Dynamic and Schema-Aware Design

**Duration:** 105 minutes

## Lesson

A workflow is **static** when the file names, sheet names, column names and
column count are baked into its tools. It works until the day the source system
is upgraded. Then it fails — and, worse, sometimes it does not fail, it just
returns a different number.

A workflow is **dynamic** when those things arrive as *data*.

### The three kinds of variation

| Variation | Example | Tool that handles it |
|---|---|---|
| **Which files** | A new month appears every 30 days | Directory, Dynamic Input, batch macro |
| **Which columns** | A column is added mid-year | Dynamic Rename, Dynamic Select, Union by name |
| **What the columns are called** | Headers arrive in Arabic | Dynamic Rename from a mapping table |

### The Dynamic Input schema error

`Dynamic Input` reads a *template* first — the schema of the first file — and
then applies it to everything else. When file 13 has an extra column, you get:

```
Error: Dynamic Input (5): The file "vat_ledger_2025-01.csv" has a different
schema than the 1st file in the set and will be skipped.
```

Note the word **skipped**. It is a warning-shaped error: the workflow completes,
the record count is lower, and nothing is red. This is the most dangerous
message in Alteryx, because a workflow that silently drops half its input still
produces a report.

Four ways out, in increasing generality:

1. **One Dynamic Input per schema generation, then Union by name.** Pragmatic
   when the generations are few and known. Brittle when a fourth appears.
2. **Read every file as flat text**, one column per line, then parse. Completely
   schema-agnostic, and completely manual.
3. **A batch macro that reads one file per iteration**, with the macro output
   set to *Auto Configure by Name*. Each iteration carries its own schema; the
   union happens at the macro boundary. This is the general answer.
4. **Conform first.** If you control the source, make the extract stable. Always
   ask this question before reaching for a tool.

We build option 1 in this module and option 3 in Module 4.

## Tools introduced

* **Directory** *(In/Out)* — lists files in a folder (optionally recursive) with
  full path, name, size, created and modified dates. The starting point of most
  dynamic file processing.
* **Dynamic Input** *(In/Out)* — reads many sources based on a template plus
  either a list of file paths, a changed file/table name, or a modified SQL
  query.
* **Dynamic Rename** *(Developer)* — renames fields from: the first row of data,
  a formula, right-input metadata, right-input rows (a mapping table), or by
  adding/removing a prefix or suffix.
* **Dynamic Select** *(Developer)* — includes or excludes fields by **type** or
  by a **formula over field metadata**, rather than by name.
* **Dynamic Replace** *(Developer)* — replaces values across selected fields
  using a condition table.
* **Field Info** *(Developer)* — a stream's metadata as data.
* **Block Until Done** *(Developer)* — releases outputs in order; needed when
  you write a file and read it back in the same workflow.

![](images/a1-m2-01.png)

*Screenshot — the Developer tool category.*

## Activity 2.1 — Meet the schema drift

> ### Practice
>
> **Dataset:** `<COURSE>\data\monthly_extracts\` — 24 files
>
> 1. New workflow: `<COURSE>\output\02_dynamic_input.yxmd`.
> 2. Add a **Directory** tool pointed at `<COURSE>\data\monthly_extracts\`.
>    Set the file specification to `vat_ledger_*.csv` so the control table is
>    excluded. Run and confirm the file count.
> 3. Add a **Dynamic Input** tool:
>    - **Input Data Source Template**: browse to `vat_ledger_2024-01.csv`
>    - **Read a List of Data Sources**: field = `FullPath`
>    - **Action**: *Change File/Table Name*
> 4. Run. Read the Messages pane carefully.
>
> ![](images/a1-m2-02.png)
>
> *Screenshot — the Dynamic Input schema warning naming the skipped files.*
>
> 5. Add a **Count Records** and note how many rows actually arrived. Compare it
>    against the total in `_control_table.csv`.
>
>    > This is the whole lesson. Write both numbers down. A workflow that
>    > reported the smaller number would have looked completely healthy.
>
> **Part B — the pragmatic fix**
>
> 6. Open three of the files in a text editor — `2024-01`, `2025-01` and
>    `2025-07` — and compare the header rows. Identify precisely what changed
>    and when.
> 7. Split the Directory output with a **Formula** and a **Filter**, or with
>    three Filters, into the three schema generations. A workable expression:
>
>    ```
>    schema_generation =
>    IF [FileName] < "vat_ledger_2025-01.csv" THEN "A"
>    ELSEIF [FileName] < "vat_ledger_2025-07.csv" THEN "B"
>    ELSE "C" ENDIF
>    ```
>
>    > Deriving the generation from a string comparison on the file name is a
>    > shortcut. It works because the naming convention sorts chronologically.
>    > Note in a Comment box that it depends on that convention — the next person
>    > will not guess.
>
> 8. Give each generation its own **Dynamic Input**, each with a template file
>    from that generation.
> 9. Conform generation C before you union it. Add a **Select** tool on the C
>    stream and rename `net_vat_payable` to `net_vat_due`.
> 10. **Union** all three, **Auto Config by Name**.
> 11. Add a **Count Records** and confirm you now have everything.
>
> **Part C — prove it stays honest**
>
> 12. Add a **Test** tool after the Union:
>     - Test type: *Error if Expression is True*
>     - Expression: `[Count] < 5280`
>     - Message: `Monthly extract volume below expected - a file was skipped or a new schema has appeared.`
> 13. Temporarily point one Dynamic Input at the wrong template and confirm the
>     Test fires.

> ### Checkpoint 2.1
>
> | Measure | Expected |
> |---|---|
> | Files matched by Directory | **24** |
> | Rows from a single naive Dynamic Input | **2,562** (12 files read, 12 skipped) |
> | Rows after the three-stream fix | **5,280** |
> | Schema generation A | 12 files, 9 columns, `2024-01` … `2024-12` |
> | Schema generation B | 6 files, 10 columns, adds `payment_reference`, `2025-01` … `2025-06` |
> | Schema generation C | 6 files, 10 columns, `net_vat_due` renamed `net_vat_payable`, `2025-07` … `2025-12` |
> | Blank `payment_reference` values in B and C | **551** of 2,718 (20.3%) |
>
> Half the data disappeared without an error. Say that sentence out loud.

## Activity 2.2 — Rename Arabic headers from a mapping table

> ### Practice
>
> **Datasets:** `<COURSE>\data\arabic_headers_extract.csv` and
> `<COURSE>\data\header_mapping_ar_en.csv`
>
> A source system delivers an extract with Arabic column headers. You cannot
> write `[الرقم الضريبي]` into thirty downstream formulas and expect anyone to
> maintain it. Nor do you want to hard-code a Select tool that breaks when a
> column is added.
>
> 1. **Input Data** → `arabic_headers_extract.csv`. Set **Code Page** to
>    **UTF-8**. Run and look at the field names.
> 2. **Input Data** → `header_mapping_ar_en.csv`, also UTF-8. Two columns:
>    `source_header_ar`, `target_header_en`.
> 3. Add a **Dynamic Rename** tool:
>    - Connect the extract to the **left** input
>    - Connect the mapping table to the **right** input
>    - **Rename Mode**: *Take Field Names from Right Input Rows*
>    - **Old Field Name**: `source_header_ar`
>    - **New Field Name**: `target_header_en`
> 4. Run. Every column now has an English name, and the mapping lives in a file
>    a business user can edit.
>
> ![](images/a1-m2-03.png)
>
> *Screenshot — Dynamic Rename in Right Input Rows mode with the Arabic mapping
> table attached.*
>
> 5. Add a **Field Info** tool on the renamed stream and Browse it. You now have
>    the workflow's metadata as data — the same trick that makes automated
>    schema checks possible.
>
>    > Read the types. **`tin` has been typed as a number.** A 15-digit VAT
>    > identifier stored as a numeric type is a precision defect waiting to
>    > happen, and Alteryx guessed it from the data without comment. Add a
>    > **Select** tool and force `tin` back to `V_String` before you go any
>    > further. This is the Intermediate data-type lesson reappearing at a point
>    > where it is easier to miss.
>
> 6. Add a **Dynamic Select**:
>    - **Select Fields by Type**: keep only numeric fields
>    - Browse the result
>    - Run it **before** and **after** your `tin` correction and compare
> 7. Switch Dynamic Select to **Select via a Formula** and try:
>
>    ```
>    Contains([Name], "date") or [Type] = "Date"
>    ```
>
>    > Dynamic Select by formula is how you write a rule such as *"mask every
>    > field whose name ends in `_id`"* once, instead of maintaining a list.

> ### Checkpoint 2.2
>
> | Measure | Expected |
> |---|---|
> | Extract rows | **300** |
> | Extract columns | **8**, all Arabic-named |
> | Mapping table rows | **8** |
> | Columns renamed | **8**, none left in Arabic |
> | Numeric fields before correcting `tin` | **2** — `tin` and `net_vat_due` |
> | Numeric fields after forcing `tin` to `V_String` | **1** — `net_vat_due` |

---

# Module 3 — Standard Macros

**Duration:** 90 minutes

## Lesson

A macro is a workflow packaged as a tool. That is the whole idea. The skill is
not building one — it is deciding *where the boundary goes*.

### What makes a good macro

A good macro has **one job**, a **stable interface**, and **no knowledge of its
caller**. Test it against three questions:

1. Could you name it in three words without using "and"?
2. Would a colleague in another department use it unchanged?
3. If the business rule inside changed, would every caller want that change?

If the answer to 3 is no, you have a shared *pattern*, not a shared *tool*, and
a copied container is more honest than a macro.

The Intermediate course gave you a perfect candidate. You built the same
two-pass date repair — DateTime, Filter, DateTime, Union, Formula, Select — in
four separate workflows. Same job, same interface, and if the repair logic
improves, everyone wants it. That is a macro.

### The four macro types

| Type | Runs | Driven by | Typical use |
|---|---|---|---|
| **Standard** | Once per workflow run | Incoming data | Reusable transformation |
| **Batch** | Once per control record | Control Parameter | One run per file, region, period |
| **Iterative** | Repeatedly until a condition | Its own output | Hierarchies, convergence, recursion |
| **Location Optimizer** | Iteratively | Spatial | Network/site selection |

### Anatomy of a standard macro

* **Macro Input** replaces Input Data. It carries *template data* that defines
  the expected schema, and a **field map** so the caller can wire their own
  field names to your template.
* **Macro Output** replaces Output Data.
* **Interface tools** — Drop Down, List Box, Text Box, Numeric Up Down, Check
  Box, Date, File Browse, Folder Browse — collect the user's choices.
* **Action tools** are the wiring. An Action tool sits between an interface tool
  and the tool whose property it changes, and says *which* property to update.
* **Interface Designer** (`Ctrl+Alt+D`) lays out the configuration panel the
  user sees, and sets the macro's type, icon and properties.

> ### The Action tool is where people get stuck
>
> An Action tool does not "pass a value". It **edits the XML of the target
> tool** before the run. When you select the Action tool you see a tree of the
> target tool's configuration; you tick the node you want replaced. If you tick
> the wrong node, nothing happens and there is no error.
>
> Two settings save most of the pain:
> * **Update Value** — replace the selected node outright.
> * **Update Value with Formula** — build the new value from the user's input,
>   which is what you need when the target expects a full expression rather than
>   a bare word.

## Tools introduced

* **Macro Input** / **Macro Output** *(Interface)*
* **Action** *(Interface)*
* **Drop Down**, **List Box**, **Text Box**, **Check Box**, **Numeric Up Down**,
  **Date**, **File Browse**, **Folder Browse** *(Interface)*
* **Error Message** *(Interface)* — blocks the run with a message when a
  condition on the user's input is met
* **Interface Designer** — `Ctrl+Alt+D`, or **View > Interface Designer**

![](images/a1-m3-01.png)

*Screenshot — the Interface tool category.*

## Activity 3.1 — Build the `Repair Mixed Dates` macro

> ### Practice
>
> **Dataset:** any stream with a mixed-format date column. Use
> `<COURSE>\data\monthly_extracts\vat_ledger_2024-01.csv` for the template, and
> the Intermediate `vat_returns_2025Q*.csv` to test against.
>
> **Part A — start from working logic**
>
> 1. Open a workflow containing your Intermediate two-pass date repair, or
>    rebuild it: **DateTime** → **Filter** on `IsNull(...)` → **DateTime** →
>    **Union** → **Formula** merge → **Select**.
> 2. **File > Save As** into `<COURSE>\macros\Repair Mixed Dates.yxmc`.
>    Saving with the `.yxmc` extension sets the workflow type for you; confirm
>    under **Workflow Configuration > Workflow > Macro: Standard Macro**.
>
> **Part B — replace the ends**
>
> 3. Right-click the **Input Data** tool → **Convert To Macro Input**. The
>    template data is now whatever that file contained, which is what the caller
>    will map against.
> 4. Open the **Macro Input** configuration and tick **Show Field Map**. This is
>    what lets a caller say "my column is called `filing_date`, yours is called
>    `transaction_date`".
> 5. Replace the terminating Browse or Output Data with a **Macro Output**.
>    Name the anchor `Output`.
>
> ![](images/a1-m3-02.png)
>
> *Screenshot — Macro Input configured with Show Field Map ticked.*
>
> **Part C — expose the choices**
>
> 6. Add a **Drop Down** interface tool. Configure the list manually:
>
>    ```
>    yyyy-MM-dd
>    dd/MM/yyyy
>    MM/dd/yyyy
>    dd-MMM-yyyy
>    yyyy/MM/dd
>    ```
>
>    Label it `Primary date format`.
> 7. Add a second **Drop Down** with the same list, labelled
>    `Fallback date format`.
> 8. Connect the first Drop Down to an **Action** tool, and the Action tool to
>    the **first DateTime** tool. In the Action configuration, find the node
>    holding the incoming format string and tick it. Set the action to
>    **Update Value**.
> 9. Repeat for the second Drop Down and the second DateTime tool.
> 10. Add a **Text Box** labelled `Output field name`, default
>     `date_clean`, wired through an Action tool to the final Select/Formula so
>     the caller controls the output column name.
>
> **Part D — make it usable**
>
> 11. Press `Ctrl+Alt+D` to open the **Interface Designer**.
>     - **Layout View**: order the three controls, group them, add help text.
>     - **Test View**: run the macro's interface without leaving the editor.
>     - **Properties**: set the macro name, description, category and a
>       custom icon.
> 12. Add an **Error Message** interface tool that blocks the run when the two
>     format drop-downs are set to the same value:
>
>     ```
>     [#1] = [#2]
>     ```
>
>     Message: `Primary and fallback formats must differ.`
>
> ![](images/a1-m3-03.png)
>
> *Screenshot — Interface Designer, Layout View, with the three controls
> arranged.*
>
> **Part E — use it**
>
> 13. Save the macro. Open a new **standard** workflow.
> 14. Right-click the canvas → **Insert > Macro** → browse to
>     `Repair Mixed Dates.yxmc`. If you registered `<COURSE>\macros` in User
>     Settings, it also appears in its own palette category — you may need to
>     restart Designer.
> 15. Feed it the four `vat_returns_2025Q*.csv` files unioned together. Map the
>     field, set the formats to `yyyy-MM-dd` and `dd/MM/yyyy`, and run.
> 16. Confirm the result matches what you produced by hand in the Intermediate
>     course.
>
> **Part F — package it**
>
> 17. A `.yxi` is a renamed zip with a specific layout. Build one:
>
>     ```
>     RepairMixedDates\
>         Config.xml            package manifest
>         icon.png              package icon
>         RepairMixedDates\
>             Config.xml        tool manifest: Name, Description,
>                               ToolVersion, CategoryName, Author, Icon
>             Repair Mixed Dates.yxmc
>             icon.png
>     ```
>
>     Select the **contents** of the outer folder — not the folder itself —
>     compress to `.zip`, then rename the extension to `.yxi`.
>
> 18. Double-click the `.yxi`. Designer offers to install it, and the tool
>     appears in the palette under the category you named.
>
>     > Compressing the outer *folder* rather than its contents adds a level to
>     > the archive and the installer will not find `Config.xml`. This is the
>     > only thing that goes wrong with `.yxi` files, and it goes wrong every
>     > time.

> ### Checkpoint 3.1
>
> | Measure | Expected |
> |---|---|
> | Macro type in Workflow Configuration | **Standard Macro** |
> | Interface controls exposed | 3 (two Drop Downs, one Text Box) |
> | Error Message fires when both formats match | yes |
> | Result on the unioned VAT returns | **4,374** rows, **0** unconverted |
> | Macro appears in the palette after registering the folder | yes |
>
> Swap macros with the person next to you and run theirs against your data. If
> it needs explaining, the interface is not finished.

## Discussion — five minutes

Name three more macro candidates in your own ZATCA workflows. For each, answer
the three questions from the top of this module. Expect at least one to fail
question 3 — that one is a pattern, not a tool.

---

# Module 4 — Batch Macros

**Duration:** 90 minutes

## Lesson

A batch macro runs **once per control record**, and stacks the results.

That single sentence answers most "how do I loop in Alteryx?" questions. If you
have a list of things — files, periods, regions, taxpayers, API pages — and the
same process must run for each, you have a batch macro.

### What makes it different

| | Standard macro | Batch macro |
|---|---|---|
| Extra input | none | **Control Parameter** (the `¿` anchor on top) |
| Runs | once | once per control record |
| Output | one stream | the runs, stacked |
| Schema across runs | fixed | **can differ** — set *Auto Configure by Name* |

That last row is the point. A batch macro is the general solution to the schema
drift you met in Module 2, because each iteration reads exactly one file and
carries exactly that file's schema. The union happens at the macro output, by
name, where differing columns become nulls instead of errors.

### Control Parameter, Action, and the run order

```
Control record  ->  Control Parameter  ->  Action tool  ->  target tool property
                                                             |
                    Macro Input (optional)  ->  ...  ->  Macro Output
```

The Action tool updates the target's configuration **before** each run. So a
batch macro whose Input Data path is driven by an Action tool reads a different
file every iteration.

### Where batch macros hurt

They are slow when the control list is long, because each iteration is a fresh
engine run. A thousand-record control table means a thousand runs. Two rules:

* Use a batch macro when the *work per item is substantial* — reading a file,
  calling an API, rendering a report.
* Do **not** use one to do row-level arithmetic that a Formula could do in a
  single pass.

## Tools introduced

* **Control Parameter** *(Interface)* — the batch macro's driving input.
* **Action** *(Interface)* — already met; now driving a file path.
* **Interface Designer > Properties** — where you set the macro type, the
  **Group By** field, and the output mode (*Auto Configure by Name* /
  *by Position*).

![](images/a1-m4-01.png)

*Screenshot — a batch macro canvas showing the Control Parameter anchor.*

## Activity 4.1 — A schema-proof monthly loader

> ### Practice
>
> **Dataset:** `<COURSE>\data\monthly_extracts\`
>
> This is Module 2's problem, solved properly.
>
> **Part A — build the macro**
>
> 1. New workflow. Save immediately as
>    `<COURSE>\macros\Load Monthly Extract.yxmc`.
> 2. **Workflow Configuration > Workflow**: set **Macro > Batch Macro**.
> 3. Add an **Input Data** tool pointing at
>    `vat_ledger_2024-01.csv`. This is only a placeholder — the Action tool
>    overwrites it on every run.
> 4. Add a **Control Parameter** tool. Label it `File path`.
> 5. Connect the Control Parameter to an **Action** tool, and the Action tool to
>    the Input Data tool.
> 6. In the Action tool configuration, expand the tree and tick the **File**
>    node — the one holding the full path. Set **Update Value**.
>
> ![](images/a1-m4-02.png)
>
> *Screenshot — the Action tool with the Input Data File node selected.*
>
> 7. Add a **Select** tool after the Input Data tool and rename
>    `net_vat_payable` to `net_vat_due` if present.
>
>    > A Select tool errors on a missing field. Use a **Dynamic Rename** in
>    > *Formula* mode instead, so the rename is a no-op when the column is
>    > absent:
>    >
>    > ```
>    > IF [_CurrentFieldName_] = "net_vat_payable" THEN "net_vat_due"
>    > ELSE [_CurrentFieldName_] ENDIF
>    > ```
>
> 8. Add a **Formula** tool creating `source_file` from the control parameter
>    value, so every row knows where it came from. Wire a second **Action** tool
>    from the Control Parameter to this Formula, using **Update Value with
>    Formula**.
> 9. Add a **Macro Output**.
> 10. Open the **Interface Designer > Properties** and set the output mode to
>     **Auto Configure by Name**.
>
> **Part B — drive it**
>
> 11. New standard workflow: `<COURSE>\output\03_batch_loader.yxmd`.
> 12. Add a **Directory** tool on `<COURSE>\data\monthly_extracts\`, file
>     specification `vat_ledger_*.csv`.
> 13. Insert your `Load Monthly Extract` macro. Connect the Directory output to
>     the **control parameter** anchor at the top of the macro.
> 14. In the macro's configuration, choose `FullPath` as the control field.
> 15. Run. Watch the Results window count the iterations.
>
> **Part C — confirm and guard**
>
> 16. Add a **Count Records** and a **Test** tool asserting the total.
> 17. Add a **Summarize** grouped by `source_file`, counting rows, and compare
>     it against `_control_table.csv` — join the two and check every period
>     matches.
>
> ![](images/a1-m4-03.png)
>
> *Screenshot — the batch macro running 24 iterations in the Results window.*

> ### Checkpoint 4.1
>
> | Measure | Expected |
> |---|---|
> | Iterations run | **24** |
> | Total rows | **5,280** |
> | Distinct `source_file` values | **24** |
> | Columns in the output | **11** (union by name: 9 base + `payment_reference` + `source_file`) |
> | Rows with null or blank `payment_reference` | **3,113** — 2,562 from generation A plus 551 blanks in B and C |
> | Comparison against `_control_table.csv` | every period's row count matches |
>
> Compare this against Activity 2.1. Same data, same answer, one tool instead of
> three Dynamic Inputs — and it will survive a fourth schema generation without
> anyone editing it.

## Activity 4.2 — One report per region

> ### Practice
>
> **Dataset:** `<COURSE>\data\prebuilt\returns_blended.csv`
>
> In the Intermediate course you produced one PDF per region using the Render
> tool's grouping option. Here is the same outcome via a batch macro, so you can
> judge when each is worth it.
>
> 1. New batch macro: `<COURSE>\macros\Regional Brief.yxmc`.
> 2. **Macro Input** carrying the blended returns.
> 3. **Control Parameter** labelled `Region`.
> 4. Add a **Filter** tool. Wire the Control Parameter through an **Action**
>    tool to the Filter's expression, using **Update Value with Formula**:
>
>    ```
>    "[region] = " + "'" + [#1] + "'"
>    ```
>
> 5. After the Filter, build a small report: **Summarize** → **Table** →
>    **Layout** → **Render**. Wire a third **Action** tool from the Control
>    Parameter to the Render tool's output file name, again with
>    **Update Value with Formula**:
>
>    ```
>    "<COURSE>\output\brief_" + [#1] + ".pdf"
>    ```
>
> 6. Add a **Macro Output** carrying a one-row summary per region, so the caller
>    gets a manifest of what was produced.
> 7. In the calling workflow, feed the macro a **Summarize** that produces the
>    distinct list of regions.
> 8. Run.
>
> > ### Which approach, when?
> >
> > | | Render grouping | Batch macro |
> > |---|---|---|
> > | Effort | one checkbox | a macro |
> > | Per-group logic can differ | no | yes |
> > | Per-group file name control | limited | full |
> > | Failure isolation | one failure stops all | can be handled per iteration |
> > | Speed on many groups | faster | slower |
> >
> > Use Render grouping when every group gets the same report. Reach for a batch
> > macro when the groups need to differ, or when a group failing must not take
> > the others down.

> ### Checkpoint 4.2
>
> | Measure | Expected |
> |---|---|
> | Distinct regions | **13** |
> | Iterations | **13** |
> | PDFs written to `<COURSE>\output\` | **13**, named `brief_<region>.pdf` |
> | Manifest rows from the Macro Output | **13** |

---

# Day 1 Wrap-Up

## What you built

| Artefact | Location |
|---|---|
| Performance baseline and a 1.7 m-row test file | `output\01_performance_lab.yxmd` |
| Schema-aware loader, three-stream version | `output\02_dynamic_input.yxmd` |
| `Repair Mixed Dates` standard macro, packaged as `.yxi` | `macros\` |
| `Load Monthly Extract` batch macro | `macros\` |
| `Regional Brief` batch macro | `macros\` |
| Batch-driven monthly load | `output\03_batch_loader.yxmd` |

You now have a macro library. Tomorrow it gains an iterative macro and an app
that drives the whole thing.

## Concepts to carry into Day 2

1. **Measure before you optimise.** Performance Profiling, not intuition.
2. **AMP exposes order-dependence; it does not create it.** Sort before any
   Multi-Row Formula, always.
3. **"Skipped" is the most dangerous word in the Messages pane.** Assert your
   row counts.
4. **A macro needs one job, a stable interface, and no knowledge of its caller.**
5. **Batch macro = once per control record.** Its output mode
   *Auto Configure by Name* is what makes schema drift survivable.
6. **The Action tool edits the target tool's configuration.** Tick the right
   node, or nothing happens and nothing complains.

## Optional overnight challenge

Extend `Load Monthly Extract`:

1. Add a Check Box interface control, `Include payment reference`, that drops
   the `payment_reference` column when unticked.
2. Add an Error Message that blocks the run when the control field passed in is
   not a valid file path.
3. Add a second Macro Output emitting one row per file with the file name, row
   count and column count — a load manifest.

We use manifests in Module 8 tomorrow.

---

*End of Advanced Day 1.*
