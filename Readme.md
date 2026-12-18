# Task 1: Specify Logic — Digital Controller (Simulated)

## 1. Overview
- **Internship:** Swynex Technologies — VLSI Design Internship (Curriculum V2, Task 01)
- **Project:** Digital Controller (Simulated)
- **Assignment:** Specify logic (truth table, clock/reset assumptions, and validation evidence)
- **Data Notice:** All inputs in `practice-data.csv` and `data-dictionary.csv` are fictional synthetic practice records. Additional validation edge cases (`T02`, `T03`) are clearly labeled synthetic examples.

## 2. Logic Specification
From the 16-row truth table in `practice-data.csv` (`T01`–`T16`):
- **Boolean Equation:** `output = (~reset) & enable & input_a & input_b`
- Only case `T08` (`reset=0, enable=1, input_a=1, input_b=1`) drives `output = 1`.
- All other 15 combinations drive `output = 0`.

## 3. Input Fields & Data Dictionary
| Field | Example | Meaning / Unit | Constraint |
| --- | --- | --- | --- |
| `case_id` | `T01` | Synthetic identifier; preserve as text | Unique text ID (`T01`–`T16`) |
| `reset` | `0` | Active-high reset (fictional practice value) | 1-bit binary `{0, 1}` |
| `enable` | `0` | Enable control (fictional practice value) | 1-bit binary `{0, 1}` |
| `input_a` | `0` | Data input A (fictional practice value) | 1-bit binary `{0, 1}` |
| `input_b` | `0` | Data input B (fictional practice value) | 1-bit binary `{0, 1}` |
| `expected_output` | `0` | Expected controller output (fictional practice value) | 1-bit binary `{0, 1}` |

## 4. Clock & Reset Assumptions
- **Clock Assumption:** The Task 1 truth table specifies purely **combinational** logic with no clock column. For upcoming Verilog RTL modeling (Task 2), this logic can either remain combinational or be registered on the **rising edge of `clk` (`posedge clk`)** if synchronous behavior is required.
- **Reset Assumption:** `reset` is **active-high** (`reset = 1` forces `output = 0`, overriding `enable`, `input_a`, and `input_b`). In Task 2 Verilog, reset should be modeled explicitly as synchronous active-high (or asynchronous if specified in the Task 2 brief).
- **Input Domain Assumption:** All control and data inputs are strictly 1-bit binary values (`0` or `1`). Missing/empty values are never silently replaced with `0` or `1`.

## 5. Validation Summary
Three validation cases were executed in Python against the specified logic and recorded in `validation-completed.csv`:
- **T01 (Normal input):** `reset=0, enable=1, input_a=1, input_b=1` → Expected `1`, Observed `1` (**PASS**, matches `practice-data.csv` row `T08`).
- **T02 (Missing or empty input, synthetic):** `reset=0, enable=1, input_a=1, input_b=<empty>` → Expected `INVALID_INPUT`, Observed `INVALID_INPUT (missing input_b)` (**PASS**).
- **T03 (Constraint violation, synthetic):** `reset=0, enable=1, input_a=2, input_b=1` → Expected `CONSTRAINT_VIOLATION`, Observed `CONSTRAINT_VIOLATION (input_a=2 not in {0,1})` (**PASS**).

## 6. Tools & Original-to-Output Workflow
- **Tools Used:** Python (`pandas`) in a local/sandbox environment to read the original CSV files, evaluate all 16 truth-table rows, and execute the 3 validation checks.
- **Workflow:**
  1. Preserved original inputs unmodified (`practice-data.csv`, `data-dictionary.csv`, `validation-template.csv`).
  2. Verified all 16 rows against `output = (~reset) & enable & input_a & input_b` and saved the output as `truth_table.csv` (16/16 rows matched).
  3. Executed 1 normal case (`T01`) and 2 synthetic edge cases (`T02`, `T03`) and saved results in `validation-completed.csv`.
  4. Documented assumptions, tools, steps, and limitations in `README.md`.

## 7. Limitations
- **Functional specification only:** No RTL Verilog code, testbench simulation waveforms, or timing/delay analysis are included in Task 1 (those belong to Tasks 2–4).
- **No synthesis/hardware constraints:** Gate-level area, power, setup/hold timing, and FPGA pin constraints are not yet defined.
- **No X/Z state modeling:** High-impedance (`Z`) and unknown (`X`) simulation states are outside the binary truth table; invalid/empty inputs are flagged during pre-check instead.

## 8. Submission Checklist Alignment
- All files contain synthetic data only; no passwords, API keys, or personal information are included.
- Original inputs and generated outputs are cleanly separated and identifiable.