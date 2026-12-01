# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:*YUVAN SHANKAR RAM K R * | | **Reg. No.:*26017383 * | |
|---|---|---|---|
| **Date:** | | **Batch / Section:*BE-CSE * | |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="1054" height="775" alt="ex-5_1" src="https://github.com/user-attachments/assets/e77cdce4-d251-444f-b2fa-edd0fd180545" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1032" height="488" alt="ex-5_2" src="https://github.com/user-attachments/assets/8121cdc4-a396-4bd8-8c31-92d722880f02" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1021" height="390" alt="ex-5_3" src="https://github.com/user-attachments/assets/6ec56503-10e3-4910-acd8-c67827a6608f" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="1006" height="370" alt="ex-5_4" src="https://github.com/user-attachments/assets/4e5c9125-fa29-4e25-8efb-422c8aef8301" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation 

<img width="980" height="775" alt="ex-5_5" src="https://github.com/user-attachments/assets/060c1fdf-ac5c-4340-a7d0-632c23c0fb66" />


### B. Load regulation 

<img width="1012" height="767" alt="ex-5_6" src="https://github.com/user-attachments/assets/84963073-d76f-489f-a41a-d2fe8f9c79b9" />


## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="965" height="532" alt="ex-5_7" src="https://github.com/user-attachments/assets/648debe9-c95a-445a-b114-ed4d4aef9de4" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="948" height="510" alt="ex-5_8" src="https://github.com/user-attachments/assets/83bc7775-813d-4580-8621-765453fcc5b7" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
