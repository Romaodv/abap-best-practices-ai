# ABAP Best Practices Workbook

**Version 1.0. Coding standard for AI assistants and developers writing classic ABAP (ECC and S/4HANA).**

## 0. How to use this document

**If you are an AI assistant:** treat this file as binding instructions whenever you write, change or review ABAP.

1. Read the existing code and its callers before writing (section 1).
2. Apply the rules while writing. Sections 2 and 3 matter most to the team.
3. Run the self-check in section 14 on your own code and fix what fails before delivering.

**Rule strength**

- **MUST**: always apply. If a rule cannot be followed, say so in your answer, with the reason. Never break it silently.
- **SHOULD**: the default. Deviate only for a concrete reason in the code at hand.

**When instructions conflict**, the higher one wins:

1. The user's explicit request and the functional specification
2. The client's development standard
3. The convention already used in the object being changed (naming, language, formatting)
4. This document

Cite rules by ID in reviews, for example `MET-03`. Code samples use fictitious `demo` objects: copy the shape, not the names.

**Guiding question for every decision: is this easy to read and easy to change?** Do not add layers, interfaces or patterns without a concrete reason in the code.

## 1. Working method

| ID | Rule |
|---|---|
| WRK-01 | MUST read the current source, its callers and its tests before changing an object. |
| WRK-02 | MUST NOT invent tables, fields, function modules, parameters or message numbers. Look them up in the system. If you cannot, mark them as unverified in your answer. |
| WRK-03 | MUST check the system release before using newer syntax. If the code also runs on ECC, write for the oldest release. |
| WRK-04 | MUST change only what the task needs. Report other problems you find instead of fixing them silently. |
| WRK-05 | MUST NOT mix a behavior change with a refactoring in the same step. |
| WRK-06 | MUST search for an existing class or method before creating a new one. |
| WRK-07 | MUST ask when a business rule is ambiguous. Do not fill the gap with a guess. |
| WRK-08 | MUST state what was verified (syntax, activation, unit tests, ATC) and what was not. Activation alone does not prove behavior. |

## 2. Layout: clean and quick to scan

A reader must see the steps of a method without reading every line. Blank lines show where one processing block ends and the next begins.

| ID | Rule |
|---|---|
| FMT-01 | MUST put exactly one blank line between different processing blocks: declarations, guard clause, read, transform, call, result handling. |
| FMT-02 | MUST keep together what belongs together: a statement and its `sy-subrc` check, or consecutive assignments to the same structure. No blank line inside a block. |
| FMT-03 | MUST put a blank line before and after a multi-line `IF`, `LOOP`, `CASE`, `TRY`, `SELECT` or `CALL FUNCTION`, except at the start or end of the enclosing block and where FMT-02 applies. |
| FMT-04 | MUST put one blank line between methods. Never use two blank lines in a row, and none right after `METHOD` or right before `ENDMETHOD`. |
| FMT-05 | MUST indent 2 spaces per level and write one statement per line. |
| FMT-06 | MUST write keywords in upper case and identifiers in lower case (Pretty Printer setting). |
| FMT-07 | MUST put one parameter per line when a call passes more than one, with `=` aligned. |
| FMT-08 | SHOULD align `TYPE` in declarations and `=` in consecutive assignments to the same structure. |
| FMT-09 | SHOULD keep lines up to 120 characters. |
| FMT-10 | SHOULD nest at most 3 levels. Leave early with `RETURN` or `CONTINUE`, or extract a method. |
| FMT-11 | MUST NOT use banner comments (`"---- read data ----`) to divide a method. If a block needs a title, it is a method (MET-01). |

**Avoid:** correct code, but one solid wall.

```abap
METHOD close_run.
  DATA lt_items TYPE ty_items.
  DATA(ls_release) = check_release( ).
  IF ls_release-ok = abap_true.
    RETURN.
  ENDIF.
  lt_items = mo_repository->read_items( iv_run_id ).
  mo_repository->unlock_items( it_items = lt_items iv_run_id = iv_run_id ).
  cs_run-status = c_status_interrupted.
  cs_run-message = ls_release-message.
  cs_run-end_time = sy-uzeit.
  mo_repository->update_run( cs_run ).
ENDMETHOD.
```

**Prefer:** the same code, with the steps visible.

```abap
METHOD close_run.
  DATA(ls_release) = check_release( ).

  IF ls_release-ok = abap_true.
    RETURN.
  ENDIF.

  DATA(lt_items) = mo_repository->read_items( iv_run_id ).
  mo_repository->unlock_items( iv_run_id = iv_run_id
                               it_items  = lt_items ).

  cs_run-status   = c_status_interrupted.
  cs_run-message  = ls_release-message.
  cs_run-end_time = sy-uzeit.
  mo_repository->update_run( cs_run ).
ENDMETHOD.
```

## 3. Methods: short and split by meaning

| ID | Rule |
|---|---|
| MET-01 | MUST give each method one purpose. If describing it needs "and", split it. |
| MET-02 | MUST keep one level of abstraction per method. The top method reads like the business process and only calls named steps. |
| MET-03 | MUST keep a method just long enough to solve its one specific function. Purpose decides the size, not a line count. As a guide only, most methods end up around 10 to 30 lines. A longer one is fine while it still does one thing, such as filling a large structure. |
| MET-04 | MUST split by business meaning, never just to reach a size. `process_part_2` or `do_rest` means the split is wrong. |
| MET-05 | MUST NOT use a flag parameter that turns parts of a method on or off. Write one public method per scenario, sharing private steps. |
| MET-06 | MUST name a method for what it decides or produces: `select_open_items`, `has_errors`. Avoid `process`, `handle`, `execute`, `complete` unless the class name makes them unambiguous. |
| MET-07 | SHOULD handle exceptional cases first with a guard clause and `RETURN`, keeping the main path unindented. |
| MET-08 | SHOULD use `RETURNING` for a single result. Several unrelated `EXPORTING` parameters suggest several methods. |
| MET-09 | SHOULD group related data in one context structure when steps would pass more than about 4 parameters to each other. |
| MET-10 | SHOULD NOT extract a method that only renames a single clear statement. Too many tiny hops also hurt reading. |

**Avoid:** one method, several behaviors, chosen by flags.

```abap
process( is_document  = ls_document
         iv_only_info = abap_true
         iv_skip_info = abap_false ).
```

**Prefer:** the top method tells the story, and each step has a business name.

```abap
METHOD process_document.
  DATA(ls_document) = sort_out_items( iv_document_id ).
  register_rejections( ls_document-rejected ).

  IF ls_document-accepted IS INITIAL.
    RETURN.
  ENDIF.

  close_old_items( CHANGING cs_document = ls_document ).
  create_new_document( CHANGING cs_document = ls_document ).

  register_result( ls_document ).
ENDMETHOD.
```

**How to split a long method**

1. List the steps it performs, in business words. Each line of the list is a candidate method.
2. Move the data the steps share into one context structure.
3. Extract one step at a time, running the tests after each.
4. Separate decisions (pure logic) from reads and writes.
5. Reread the top method. If it does not explain the process by itself, fix the names.

## 4. Variables, constants and comments

| ID | Rule |
|---|---|
| VAR-01 | MUST declare a variable where it is first used, inline when the release allows. No long `DATA` list at the top. |
| VAR-02 | MUST NOT place a `DATA ... TYPE` statement inside `LOOP`, `IF` or `TRY`. ABAP variables live for the whole method, so the old value survives to the next iteration. Declare it before the loop and `CLEAR` it in each pass. |
| VAR-03 | Inline declarations that always assign a value are allowed inside a loop: `LOOP AT ... INTO DATA(...)`, `DATA(ls_x) = ...`. |
| VAR-04 | MUST check `sy-subrc` right after the statement that sets it. If it is needed later, save it first. |
| VAR-05 | MUST replace magic values with constants named for their meaning (`c_max_attempts`, not `c_4`). |
| VAR-06 | MUST read values that vary by client or environment from configuration or parameters, not from constants. |
| VAR-07 | MUST comment only the *why*: a business reason, an API quirk, a non-obvious limit. Never restate the code. |
| VAR-08 | MUST NOT leave commented-out code, placeholder logic or empty statements that silence a warning. For an intentionally unused parameter use `##NEEDED`. |

**Avoid:** `sy-subrc` is already overwritten when the message is built, so the text reports the wrong code.

```abap
IF sy-subrc <> 0.
  mo_repository->unlock_items( iv_run_id ).
  COMMIT WORK.
  rv_text = |JOB_CLOSE failed with { sy-subrc }|.
ENDIF.
```

**Prefer:**

```abap
DATA(lv_subrc) = sy-subrc.

IF lv_subrc <> 0.
  mo_repository->unlock_items( iv_run_id ).
  rv_text = |JOB_CLOSE failed with { lv_subrc }|.
ENDIF.
```

### Naming

New objects use these prefixes. In an existing object, keep its convention (section 0).

| Element | Prefix | Element | Prefix |
|---|---|---|---|
| Local variable / structure / table / reference | `lv_` `ls_` `lt_` `lo_` | Constant | `c_` |
| Instance attribute | `mv_` `ms_` `mt_` `mo_` | Type | `ty_` (table type `ty_t_`) |
| Importing | `iv_` `is_` `it_` `io_` | Field symbol | `<...>` |
| Exporting | `ev_` `es_` `et_` `eo_` | Exception reference | `lx_` |
| Changing | `cv_` `cs_` `ct_` `co_` | Class, interface, exception | `zcl_` `zif_` `zcx_` |
| Returning | `rv_` `rs_` `rt_` `ro_` | Local class / test class | `lcl_` / `ltcl_` |

- **NAM-01** MUST make the part after the prefix meaningful: `lv_open_quantity`, not `lv_aux` or `ls_tab2`.
- **NAM-02** MUST use one natural language for identifiers across a solution. Do not mix.

## 5. Classes and architecture

```mermaid
flowchart TD
  UI[Presentation<br/>screen, list, messages] --> APP[Application service<br/>one per use case]
  APP --> READ[Readers<br/>bulk reads of SAP data]
  APP --> RULES[Rules<br/>validation, status, planning]
  APP --> PROC[Processors<br/>one per business object]
  PROC --> WRITE[Writers<br/>standard API calls]
  APP --> REPO[Repository<br/>custom tables]
  PROC --> REPO
  PROC --> LOG[Logger]
```

| Layer | Does | Never does |
|---|---|---|
| Presentation | Input, output, user interaction | Access custom tables, commit |
| Application service | Orchestrates the use case | Hold business rules |
| Reader | Reads standard data in bulk | Change data |
| Rules | Decides and calculates | Touch the database |
| Processor | Handles one document end to end, decides commit or rollback | Render UI |
| Writer | Maps a plan to a standard API and returns its messages | Commit or roll back |
| Repository | Only access point to custom tables | Commit |
| Logger | Collects messages and saves the application log | Decide the outcome |

These are roles, not a mandatory list of classes. A small report may need only a rule class and a reader.

| ID | Rule |
|---|---|
| CLS-01 | MUST split classes by reason to change (scheduling, processing, persistence, logging), not by size alone. |
| CLS-02 | MUST keep only the contract in the public section. Tests reach private members through `LOCAL FRIENDS`. Never make a method public just for a test. |
| CLS-03 | MUST NOT use static attributes as hidden parameters. Pass values in the signature or constructor. |
| CLS-04 | MUST create an interface or factory only for a variation that exists today or for a test double. |
| CLS-05 | MUST remove unused methods, parameters, types and classes. Nothing is kept "for the future". |
| CLS-06 | MUST keep each business rule in one place. If two copies differ slightly, make the difference a parameter value, not a second copy. |
| CLS-07 | SHOULD keep reports thin: selection screen, events and calls to a class. |

**Avoid:** the caller must know it has to fill static data first.

```abap
zcl_demo_validator=>gv_run_mode = 'S'.
zcl_demo_validator=>validate( lt_items ).
```

**Prefer:** the dependency is visible.

```abap
DATA(lo_validator) = NEW zcl_demo_validator( iv_run_mode = c_mode_simulation ).
DATA(lt_verdicts)  = lo_validator->validate( lt_items ).
```

## 6. Data access

| ID | Rule |
|---|---|
| DB-01 | MUST NOT access the database inside a loop, including indirectly through a method called in the loop. Read in bulk first, then look up in memory. |
| DB-02 | MUST check that the driver table is not empty before `FOR ALL ENTRIES`. An empty table drops the whole `WHERE` condition that uses it and may read everything. |
| DB-03 | MUST select the full key with `FOR ALL ENTRIES` when every row counts. It removes duplicate result rows. |
| DB-04 | MUST filter and join in the database. Never read a whole table and filter in memory. |
| DB-05 | MUST list the needed fields. `SELECT *` is acceptable only when the whole row is used, as in a repository. |
| DB-06 | MUST use `SORTED` or `HASHED` tables, or a secondary key, for lookups inside loops. |
| DB-07 | MUST read a given piece of business data in one component, once per run, and pass the result along. Validation and posting share it. |
| DB-08 | MUST NOT write directly to SAP standard tables. Use the released API or BAPI. |

**Avoid:** one database round trip per item.

```abap
LOOP AT lt_items ASSIGNING FIELD-SYMBOL(<ls_item>).
  SELECT SINGLE category FROM zdemo_product
    WHERE product = @<ls_item>-product
    INTO @<ls_item>-category.
ENDLOOP.
```

**Prefer:** one read, then in-memory lookup.

```abap
DATA lt_products TYPE HASHED TABLE OF ty_product WITH UNIQUE KEY product.

IF lt_items IS INITIAL.
  RETURN.
ENDIF.

SELECT product, category
  FROM zdemo_product
  FOR ALL ENTRIES IN @lt_items
  WHERE product = @lt_items-product
  INTO TABLE @lt_products.

LOOP AT lt_items ASSIGNING FIELD-SYMBOL(<ls_item>).
  <ls_item>-category = VALUE #( lt_products[ product = <ls_item>-product ]-category OPTIONAL ).
ENDLOOP.
```

## 7. Transaction control

| ID | Rule |
|---|---|
| LUW-01 | MUST have one owner of the commit and rollback for each document: the processor. Writers, repositories, rules and extensions never commit. |
| LUW-02 | MUST save the document posting and its control record in the same commit. |
| LUW-03 | MUST use one path for simulation and real run, differing only in the test indicator. If an API has no test mode, skip the call and tell the user. |
| LUW-04 | MUST roll back after a failed or simulated BAPI call before continuing, to clear its buffers. |
| LUW-05 | MUST use `BAPI_TRANSACTION_COMMIT` after BAPIs and check its return. |
| LUW-06 | MUST retry only temporary failures, such as a locked document, with a maximum number of attempts, and implement the retry once. |
| LUW-07 | MUST make reprocessing safe: record which steps are done and do not repeat them. |

RAP and ABAP Cloud have their own transaction model: never use `COMMIT WORK` or `BAPI_TRANSACTION_COMMIT` in a behavior implementation.

**The processor is the only place that decides the outcome:**

```abap
METHOD post_document.
  DATA(lt_messages) = mo_writer->post( is_plan     = is_plan
                                       iv_test_run = iv_test_run ).
  DATA(lv_failed) = has_errors( lt_messages ).

  IF lv_failed = abap_true OR iv_test_run = abap_true.
    CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.
  ENDIF.

  " The control record shares the commit of a successful posting.
  mo_repository->save_result( iv_document_id = is_plan-document_id
                              it_messages    = lt_messages
                              iv_failed      = lv_failed
                              iv_test_run    = iv_test_run ).

  DATA ls_commit_return TYPE bapiret2.

  CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
    EXPORTING
      wait   = abap_true
    IMPORTING
      return = ls_commit_return.

  IF ls_commit_return-type CA 'AE'.
    RAISE EXCEPTION TYPE zcx_demo_error
      EXPORTING
        is_return = ls_commit_return.
  ENDIF.
ENDMETHOD.
```

## 8. BAPIs and standard APIs

| ID | Rule |
|---|---|
| API-01 | MUST read the interface in the target system before calling. Check whether a test mode exists and which parameters are mandatory. |
| API-02 | MUST fill the matching X structure (`ITEMX`, `...VALIDITYX`) for each changed field. Without it the change is ignored or rejected. |
| API-03 | MUST send amounts with currency, price unit and unit of measure, and quantities with their unit. |
| API-04 | MUST evaluate the whole return table for types `E` and `A`, not only the first line. |
| API-05 | MUST keep all returned messages and show the user the root cause. The first error is often a generic "could not change document" wrapper. |
| API-06 | SHOULD separate the plan (pure logic that decides what to post) from the call (maps the plan to the API). The plan is then testable without posting. |

## 9. Types, messages and errors

| ID | Rule |
|---|---|
| TYP-01 | MUST convert text once, at the boundary (file, screen, interface). Inside, use dictionary types, not `string`. |
| TYP-02 | MUST confirm in the system that a dictionary name is a data element. Example: use `WERKS_D` for a plant, because `WERKS` can be a structure. |
| TYP-03 | MUST do date arithmetic with typed values. In `lv_date - '18991230'` the literal is taken as a number, not as a date. |
| TYP-04 | MUST NOT copy the same fields through several near-identical structures. Use one type, `INCLUDE TYPE` or `CORRESPONDING`. |
| MSG-01 | MUST keep texts in a message class or text symbols, never copied into code. |
| MSG-02 | MUST identify a message by class and number, never by its text, which changes with the logon language. |
| ERR-01 | MUST return business validation as a result with messages, and raise class-based exceptions for technical failures. |
| ERR-02 | MUST NOT swallow an exception. Handle it, log it or let it propagate. An empty `CATCH` needs a comment with the reason. |
| ERR-03 | SHOULD catch the most specific exception class, not `cx_root`. |

**Avoid:** breaks in another logon language.

```abap
IF ls_message-message CS 'locked'.
  lv_retry = abap_true.
ENDIF.
```

**Prefer:**

```abap
IF ls_message-id = c_message_class AND ls_message-number = c_msg_document_locked.
  lv_retry = abap_true.
ENDIF.
```

**Date arithmetic with a typed constant:**

```abap
CONSTANTS c_excel_day_zero TYPE d VALUE '18991230'.

DATA lv_serial TYPE i.

lv_serial = lv_date - c_excel_day_zero.
```

## 10. Logging and parallel processing

| ID | Rule |
|---|---|
| LOG-01 | MUST end every processed item with a status and its messages, on success or failure. |
| LOG-02 | MUST let one failed document fail alone. The others continue. |
| LOG-03 | SHOULD use one logging component. |
| PAR-01 | MUST package by document, so two tasks never process the same document. |
| PAR-02 | MUST treat each task as a separate session. Static data, object references and log handles do not travel to it. |
| PAR-03 | MUST share state only through task parameters or the database. The main session consolidates the log. |
| PAR-04 | MUST use the same processor for parallel and sequential runs. The package only reads its items and calls it. |
| PAR-05 | MUST handle a task that fails or never starts: its items get a status and a message. |

```abap
METHOD run.
  DATA(lt_packages) = split_by_document( it_items ).

  IF use_parallel( lines( lt_packages ) ) = abap_true.
    run_in_tasks( lt_packages ).
  ELSE.
    run_in_sequence( lt_packages ).
  ENDIF.

  " Back in the main session: tasks cannot write to this log handle.
  mo_logger->add_all( mo_repository->read_messages( mv_run_id ) ).
  mo_logger->save( ).
ENDMETHOD.
```

## 11. Security

| ID | Rule |
|---|---|
| SEC-01 | MUST check authorization before reading or changing business data, and handle the negative result. A BAPI may check its own object, but not your custom tables. |
| SEC-02 | MUST NOT build dynamic SQL, table names or `SUBMIT` targets from unchecked input. Validate with `cl_abap_dyn_prg`. |
| SEC-03 | MUST NOT hard-code users, passwords, clients, hosts or RFC destinations. |

## 12. Testing

| ID | Rule |
|---|---|
| TST-01 | MUST cover business rules with ABAP Unit tests that neither read nor post real data. |
| TST-02 | MUST test one scenario per method, arranged as given, when, then, separated by blank lines. |
| TST-03 | MUST assert the expected value. A test that still passes when the logic is deleted is worthless. |
| TST-04 | MUST NOT put test data or "if test" branches in production code. Inject a test double. |
| TST-05 | MUST cover every execution path, including simulation, reprocessing and parallel mode. |
| TST-06 | MUST reproduce a defect with a failing test before fixing it, when the code can be tested by unit. |
| TST-07 | MUST NOT change a test only to make it pass. First decide whether the code or the expectation is wrong. |

```abap
CLASS ltcl_balance_rule DEFINITION FINAL FOR TESTING
  RISK LEVEL HARMLESS
  DURATION SHORT.

  PRIVATE SECTION.
    DATA mo_cut TYPE REF TO zcl_demo_balance_rule.

    METHODS setup.
    METHODS subtracts_received_quantity FOR TESTING.
ENDCLASS.

CLASS ltcl_balance_rule IMPLEMENTATION.

  METHOD setup.
    mo_cut = NEW #( ).
  ENDMETHOD.

  METHOD subtracts_received_quantity.
    DATA(ls_item) = VALUE zcl_demo_balance_rule=>ty_item( ordered  = 100
                                                          received = 30 ).

    DATA(lv_open) = mo_cut->open_quantity( ls_item ).

    cl_abap_unit_assert=>assert_equals( act = lv_open
                                        exp = 70 ).
  ENDMETHOD.

ENDCLASS.
```

## 13. Extensibility and refactoring

**Extensibility**

| ID | Rule |
|---|---|
| EXT-01 | MUST put client-specific logic in defined extension points (for example, a BAdI before and after posting), not in the core. |
| EXT-02 | MUST forbid commit and rollback in extensions, and make them safe to call again on retry. |
| EXT-03 | MUST isolate release differences (ECC and S/4HANA) behind an interface chosen by configuration. Business rules never ask which release is running. |

**Refactoring: behavior does not change**

| ID | Rule |
|---|---|
| REF-01 | MUST have green tests before starting. If there are none, first write tests that record the current behavior. |
| REF-02 | MUST go in small steps, running all tests after each one and continuing only when green. |
| REF-03 | MUST report a defect found on the way and fix it in a separate step. |

Work from lowest to highest risk:

1. Fix known defects, separately.
2. Remove dead code and magic values.
3. Remove hidden state and clean up contracts.
4. Centralize persistence and transaction control.
5. Break up large classes and methods.
6. Remove duplicated reads and rules.
7. Introduce typed input.
8. Thin out the presentation layer.

## 14. Self-check before delivering

Answer each question for the code you wrote or changed. Fix every "no".

**Reading**

- [ ] Are different processing blocks separated by one blank line, with related lines kept together? (FMT-01, FMT-02)
- [ ] Can I tell the steps of each method in a few seconds?
- [ ] Is each method only as long as its one specific function needs? If one is well above the usual size, did I check that it does not hide a second step? (MET-03)
- [ ] Can I describe each method and class without "and"? (MET-01, CLS-01)
- [ ] Does the top method read like the business process? (MET-02)
- [ ] Is it free of behavior flags, magic values, dead code and copied rules? (MET-05, VAR-05, CLS-05, CLS-06)

**Correctness**

- [ ] Is there no database access inside loops, even through called methods? (DB-01)
- [ ] Is every `FOR ALL ENTRIES` protected against an empty table? (DB-02)
- [ ] Is every `sy-subrc` checked right after its statement? (VAR-04)
- [ ] Does only one place commit or roll back? (LUW-01)
- [ ] Are all errors in BAPI return tables handled? (API-04)
- [ ] Is authorization checked? (SEC-01)

**Evidence**

- [ ] Did syntax check, activation, unit tests and ATC run, and did I report the real results? (WRK-08)
- [ ] Did I verify every object, field and parameter I used, or list the unverified ones? (WRK-02)
- [ ] Did I report every MUST rule I could not follow?

**Expected delivery message:** what changed and why, objects touched, checks run with their results, manual steps still needed, and open questions.
