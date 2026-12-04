## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | kishore M | **Reg. No.:** | 26018369 |
|---|---|---|---|
| **Date:** |3/12/2026 | **Batch / Section:** | 19EE305-260DJ121|

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/132f050e-721e-4ac3-aad7-642226d00f39" />

### B. KCL circuit diagram
<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/f9f5e305-38b6-4888-96b2-b100fbe0bdb6" />

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1050" height="600" alt="kvl" src="https://github.com/user-attachments/assets/4b099d43-abc5-41a9-a35a-2b2b5bfac33a" />




### B. KCL simulation

<img width="1015" height="600" alt="kcl" src="https://github.com/user-attachments/assets/a8dca9a6-90b0-4687-bdb4-c679f0a5bfe4" />




## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 16.67 |  27.78| 55.56|100 |
| Practical |100 |16.68 |27.80 |55.60 |100.08 |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |100 |1.58 |1.05 |0.53 |- |1.58 |
| Practical | 100 |1.58 |1.05 |0.53 |- |1.58 |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

a.   KVL:
 
<img width="1600" height="912" alt="image" src="https://github.com/user-attachments/assets/84a7a87c-45ae-43cc-a67e-1f3e29bb3797" />
<img width="1600" height="867" alt="image" src="https://github.com/user-attachments/assets/5d44c359-b9ab-408a-97c7-b3a4336f8f7f" />


### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1599" height="1350" alt="image" src="https://github.com/user-attachments/assets/24363763-405a-4a8d-b8db-4f4d9edc0366" />
<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/c55119ac-f620-425c-b22c-2769a26776d9" />



## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
