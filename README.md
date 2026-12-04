# 1-Bit Mirror Full Adder — Full-Custom CMOS VLSI Layout & Post-Layout Verification

## Overview

This project presents the schematic design, full-custom physical layout, physical verification (DRC/LVS), parasitic extraction (PEX), and post-layout transient simulation of a **1-Bit Mirror Full Adder** (`VLSI_Mirror_FA_sym`) implemented in a **180 nm CMOS technology** (`ts018_scl_prim` PDK) using **Cadence Virtuoso** and **Siemens Calibre**.

The mirror adder topology is chosen for its symmetrical Pull-Up Network (PUN) and Pull-Down Network (PDN), compact 28-transistor implementation, and minimized carry-propagation delay.

---

## Project & Author Details

* **Author:** Diya Tahliyani (`26250012`)
* **Institution:** Indian Institute of Technology Gandhinagar (IITGN)
* **Library Name:** `VLSI_Ram_Diya`
* **Cell Name:** `VLSI_Mirror_FA_sym`
* **Testbench Cell:** `VLSI_Mirror_FA_sym_tb`

---

## Circuit Architecture & Design Specifications

### Boolean Equations
The mirror adder computes inverted carry-out ($\overline{C_{out}}$) and inverted sum ($\overline{S}$) directly using compound CMOS gates, followed by two static CMOS inverters to restore non-inverted outputs ($C_{out}$ and $S$):

$$
\overline{C_{out}} = \overline{A \cdot B + C_{in} \cdot (A + B)}
$$

$$
\overline{S} = \overline{A \cdot B \cdot C_{in} + \overline{C_{out}} \cdot (A + B + C_{in})}
$$

### Technology & Transistor Sizing (`180 nm` PDK)

| Parameter | Specification |
| :--- | :--- |
| **Process Technology / PDK** | 180 nm CMOS (`ts018_scl_prim`) |
| **Design & Simulation Suite** | Cadence Virtuoso (Schematic Editor L, Layout Suite XL, ViVA XL) |
| **Physical Verification & PEX** | Siemens Calibre Interactive (`nmDRC`, `nmLVS`, `xRC` v2022.2_15.10) |
| **Supply Voltage ($V_{DD}$)** | $1.8\text{ V}$ |
| **Total Instances / Nets / Pins** | 28 Transistors (14 PMOS + 14 NMOS), 19 Nets, 7 Pins (`A`, `B`, `Cin`, `S`, `Cout`, `VDD`, `gnd`) |
| **PMOS Device (`pmos_18` / `p18`)** | Width $W_p = 0.84\ \mu\text{m}$ ($w_f = 0.84\ \mu\text{m}$), Length $L = 0.18\ \mu\text{m}$, $m = 1, nf = 1$ |
| **NMOS Device (`nmos_18` / `n18`)** | Width $W_n = 0.42\ \mu\text{m}$ ($w_f = 420\text{ nm}$), Length $L = 0.18\ \mu\text{m}$, $m = 1, nf = 1$ |

---

## Physical Layout Implementation

The physical layout (`VLSI_Mirror_FA_sym` layout view) was built in **Cadence Virtuoso Layout Suite XL** using the `ts018_scl_prim` standard cells and routing layers:

* **N-Well & Substrate Taps:** Proper N-well regions (`WN`) tied to `VDD` and P-substrate ties connected to `gnd` to prevent latch-up.
* **Multi-Layer Routing:**
  * **Polysilicon (`GC`):** Gate interconnects for matching PMOS and NMOS transistor pairs.
  * **Metal 1 & Metal 2:** Local source/drain interconnections (`net5`, `net17`, `net22`, `Cout_bar`, `S_bar`), `VDD`, and `gnd` power distribution.
  * **Upper Metal Layers:** Global/long-distance intermediate signal routing (`net3`, `net32`, `net39`, `net43`) across the cell without congestion.
* **Pin Alignment:** All 7 I/O and power pins (`A`, `B`, `Cin`, `S`, `Cout`, `VDD`, `gnd`) are cleanly labeled and placed for seamless integration into multi-bit adders (such as `Fourbit_Mirror_FA`).

---

## Verification & Parasitic Extraction (Calibre)

### 1. Design Rule Check (`Calibre nmDRC`)
* Executed 421 rule checks on `VLSI_Mirror_FA_sym`.
* **Result:** **Clean (`0` design errors)**. *(Note: Standard PDK-level density/waiver checks `DC1`, `DC2`, `3R_LT15`, `6W`, `9X`, and `11X` were waived as known PDK-level warnings).*

### 2. Layout Versus Schematic (`Calibre nmLVS`)
* Compared extracted layout netlist (`VLSI_Mirror_FA_sym.sp`) against schematic source netlist (`VLSI_Mirror_FA_sym.src.net`).
* **Result:** **`CORRECT` (Clean LVS match)** — All 28 devices, 19 nets, and 7 ports matched with zero discrepancies.

### 3. Parasitic Extraction (`Calibre xRC / PEX`)
* Extracted layout parasitics into a **Calibre View** (`CH_SA24 VLSI_Mirror_FA_sym calibre`) containing distributed parasitic resistors and coupling/ground capacitors (e.g., extracted capacitances in the femtofarad/attofarad range and interconnect resistances in the milliohm-to-ohm range).

---

## Post-Layout Simulation & Waveforms

Post-layout transient analysis was performed in **Cadence Virtuoso (Spectre / ViVA XL)** using the extracted Calibre view inside `VLSI_Mirror_FA_sym_tb`:

* **Testbench Stimulus (`0 ns` to `50 ns`):**
  * $V_{DD} = 1.8\text{ V}$ DC supply.
  * Pulse inputs applied to `A`, `B`, and `Cin` with $V_1 = 0\text{ V}$, $V_2 = 1.8\text{ V}$, and rise/fall transition times $t_r = t_f = 10\text{ ps}$.
* **Transient Response Verification:**
  * All 8 input combinations of $(A, B, C_{in})$ were exercised over the $50\text{ ns}$ simulation window.
  * Both outputs (`S` and `Cout`) achieved full rail-to-rail voltage swings ($0\text{ V}$ to $1.8\text{ V}$) with minor switching overshoots/undershoots ($\approx 2.04\text{ V}$ peak / $-0.23\text{ V}$ dip) caused by extracted coupling capacitances, confirming accurate logical functionality under real layout parasitics.

---

