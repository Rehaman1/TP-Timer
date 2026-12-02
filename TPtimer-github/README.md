# TP Pulse Timer on Arduino Uno with OpenPLC

A Ladder Diagram (IEC 61131-3) program that uses a **TP (pulse) timer** to switch an output ON for **exactly 5 seconds** each time an input turns ON. It was built in **OpenPLC Editor** for an **Arduino Uno R3** used as a PLC.

| Item | Value |
|---|---|
| Language | Ladder Diagram (LD) |
| Timer | `TP` (pulse timer), from **Standard Function Blocks** |
| Pulse length | `T#5s` |
| Hardware test | ⬜ To be verified (update this after testing) |

---

## Table of contents

- [How it works](#how-it-works)
- [Timing diagram](#timing-diagram)
- [Hardware](#hardware)
- [I/O map](#io-map)
- [Wiring](#wiring)
- [Ladder logic](#ladder-logic)
- [Test procedure](#test-procedure)
- [TP vs TON vs TOF](#tp-vs-ton-vs-tof)
- [Build and upload](#build-and-upload)
- [Troubleshooting / lessons learned](#troubleshooting--lessons-learned)
- [Repository structure](#repository-structure)
- [Possible extensions](#possible-extensions)
- [Safety notes](#safety-notes)
- [License](#license)

---

## How it works

When input **`A`** changes from OFF to ON, the TP timer starts and output **`B`** turns ON for **5 seconds**, then OFF again.

- The pulse is always **exactly 5 s**, whether `A` is held for a long time or only pressed briefly.
- While a pulse is running, pressing `A` again has **no effect** (TP is not retriggerable).
- To start a new pulse, `A` must go **OFF and then ON again** after the current pulse has finished.

### Timer pins

| Pin | Direction | Connected to | Meaning |
|---|---|---|---|
| `IN` | Input | `A` | Starts the pulse on a rising edge (OFF → ON) |
| `PT` | Input | `T#5s` | **Preset time**: length of the pulse |
| `Q` | Output | `B` | TRUE while the pulse is running |
| `ET` | Output | (not connected) | **Elapsed time**: how long the pulse has been running |

### Equivalent Structured Text

```iecst
TP0(IN := A, PT := T#5s);
B := TP0.Q;
```

---

## Timing diagram

```
A (input)     ___┌──────────────────────┐______┌┐______________
                 │                      │      ││
B (output)    ___┌──────────┐___________________┌──────────┐____
                 │   5 s    │                   │   5 s    │
                 
ET            0  /‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾\0______/‾‾‾‾‾‾‾‾‾‾\0___
                 counts 0 → 5 s, holds at 5 s while A stays ON,
                 resets to 0 when A goes OFF after the pulse
```

- **Case 1 (left):** `A` held longer than 5 s → `B` is ON for 5 s only.
- **Case 2 (right):** `A` pressed briefly → `B` still stays ON for the full 5 s.

---

## Hardware

| Item | Qty | Notes |
|---|---|---|
| Arduino Uno R3 (ATmega328P) | 1 | Genuine or compatible clone |
| USB-B cable | 1 | Must be a data cable, not charge-only |
| Push button | 1 | Normally open (NO) |
| 10 kΩ resistor | 1 | Pull-down for the input |
| Breadboard and jumper wires | – | |
| Relay module (optional) | 1 | To switch a real load instead of the on-board LED |

**Software tested with:**

- OpenPLC Editor v4 (STruC++ 0.8.1, Arduino CLI 1.4.1)
- Windows, Arduino Uno on `COM3`

---

## I/O map

| Variable | Class | Type | Location | Uno pin | Function |
|---|---|---|---|---|---|
| `A` | Local | BOOL | `%IX0.0` | D2 | Start input (button) |
| `B` | Local | BOOL | `%QX0.0` | D13 | Pulse output (on-board **L** LED) |
| `TP0` | Local | TP | (none) | – | Timer instance (memory for the TP block) |

Variables table in OpenPLC Editor:

![Variables table](docs/images/variables-table.png)

Pin mapping (**Device → Configuration → Pin Mapping**):

| Pin | Type | Address |
|---|---|---|
| 2 | Digital Input | `%IX0.0` |
| 13 | Digital Output | `%QX0.0` |

![Pin mapping](docs/images/pin-mapping.png)

The **Location** in the variables table must match the **Address** in the Pin Mapping.

---

## Wiring

```
INPUT A:  5V ──[push button]──┬── D2
                              └──[10 kΩ]── GND

OUTPUT B: D13 → on-board "L" LED (no wiring needed)
          optional: D13 → relay module IN, 5V → VCC, GND → GND
```

**Quick test without a button:** connect D2 to GND with a jumper wire. To "press" the button, move the wire from GND to 5V; to "release" it, move it back to GND.

---

## Ladder logic

```
        A          ┌──────┐                                 B
 |─────] [─────────┤IN   Q├─────────────────────────────────( )─────|
                   │  TP  │
           T#5s ───┤PT  ET├──
                   └──────┘
                     TP0
```

![Ladder rung in OpenPLC Editor](docs/images/ladder-rung.png)

---

## Test procedure

| # | Action | Expected result (L LED) | Result |
|---|---|---|---|
| 1 | Power on, D2 on GND | OFF | ⬜ |
| 2 | Move D2 to 5V and back to GND within 1 s | ON for **5 s**, then OFF | ⬜ |
| 3 | Hold D2 on 5V for 10 s | ON for **5 s**, then OFF (even though A is still ON) | ⬜ |
| 4 | During a pulse, move D2 GND → 5V → GND again | Pulse is **not** extended (still 5 s from the first press) | ⬜ |
| 5 | After the pulse, D2 GND → 5V again | A new 5 s pulse starts | ⬜ |

*(Replace ⬜ with ✅ once tested on the board.)*

---

## TP vs TON vs TOF

All three timers are in **Library → Standard Function Blocks** and have the same pins (`IN`, `PT` → `Q`, `ET`).

| Timer | Name | Behaviour | Typical use |
|---|---|---|---|
| **TP** | Pulse | `Q` ON for exactly `PT` after `IN` turns ON | Fixed-length pulse (horn, solenoid kick) |
| **TON** | On-delay | `Q` turns ON `PT` **after** `IN` turns ON; OFF as soon as `IN` turns OFF | Delayed start ("start motor 5 s after button") |
| **TOF** | Off-delay | `Q` ON immediately; stays ON for `PT` **after** `IN` turns OFF | Run-on ("keep fan on 10 s after stop") |

To try the others, replace `TP` with `TON` or `TOF` in the same rung.

---

## Build and upload

1. Open the project folder in **OpenPLC Editor**.
2. **Device → Configuration**
   - Device: **Arduino Uno**
   - Communication Port: the Uno's COM port (e.g. `COM3`)
3. Check the **Pin Mapping** matches the [I/O map](#io-map).
4. Close any other program using the COM port (Arduino IDE, Serial Monitor, Modbus tools).
5. Click **Build** to compile and upload.
6. Click **Connect**, then start the **debugger** to watch the timer live.
7. Run the [test procedure](#test-procedure).

---

## Troubleshooting / lessons learned

| Problem | Cause | Fix |
|---|---|---|
| Build error on `PT` | Time written as `1s` or `5` | Use an IEC time literal: `T#5s`, `T#500ms`, `T#1m30s` |
| Can't type `#` | Keyboard layout | German keyboard: `#` key next to Enter; US: Shift+3; any Windows PC: Alt + 3 5 on the number pad |
| Build error on `ET` | An address such as `%MD0` connected to `ET` | Leave `ET` unconnected, or connect a variable of type **TIME** with no Location |
| `Location is invalid` | Variable type doesn't match the address (e.g. DINT on `%IX0.0`) | Use **BOOL** for `%IX` / `%QX` addresses |
| `Undeclared variable 'TP0'` | Timer instance missing from the variables table | Add `TP0` with Type **TP** |
| `located variable has no producer` | Location not present in the Pin Mapping | Add the pin with the same address and the correct direction (Input / Output) |
| Output pulse looks shorter/longer than expected | Input bouncing or floating | Use a 10 kΩ pull-down; keep jumper wires firmly on GND/5V |
| Port busy / upload fails | Another program has the COM port open | Close Arduino IDE, Serial Monitor, QModMaster, etc. |

---

## Repository structure

```
.
├── README.md            ← this report
├── _config.yml          ← GitHub Pages settings
├── .gitignore           ← excludes build output
├── docs/
│   └── images/          ← screenshots used in this report
└── TP_Timer/            ← OpenPLC Editor project folder
```

> Copy your OpenPLC project folder into the repository (rename it to `TP_Timer/` or update this section to match). The `build/` folder inside it is generated on every build and is not needed.

---

## Possible extensions

- Connect `ET` to a **TIME** variable (e.g. `Elapsed`) and watch it count up in the debugger.
- Swap `TP` for **TON** or **TOF** and compare the behaviour.
- Use a **comparison block** (`GT`) on `ET` to switch a second output half-way through the pulse.
- Convert `ET` to milliseconds with `TIME_TO_INT` and read it over **Modbus**.
- Drive a **relay module** for a real load (lamp, buzzer, solenoid).

---

## Safety notes

- Arduino I/O pins are **5 V, max ~20 mA**. Never connect 24 V industrial signals directly.
- Do not drive motors, solenoids or other loads directly from a pin. Use a relay or transistor module.
- If you switch mains voltage with a relay, use an enclosed module and keep the circuit unpowered while wiring.
- An Arduino is **not** a safety-rated controller. Do not use this for emergency stops or safety-critical machines.

---

## License

Add a license of your choice (for example MIT) in a `LICENSE` file.
