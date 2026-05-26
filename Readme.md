# 📂 gpdk045/gpdk045/ — Simplified Breakdown

> Total: **93 folders** (device cells) + **35 files** (configuration/rules/scripts)
> Think of this like a **component shop** — each folder = one electronic component you can use in your circuit.

---

# PART 1: THE 93 DEVICE FOLDERS (Grouped by Type)

---

## 🔵 GROUP 1: NMOS Transistors (12 folders)

These are **N-channel MOSFETs** — the most basic building block of digital/analog circuits.

| Folder | Full Meaning | Voltage | Threshold | Terminals |
|--------|-------------|---------|-----------|-----------|
| `nmos1v` | N-MOS, 1 Volt | 1V (core) | Standard | 4-pin (D,G,S,B) |
| `nmos1v_3` | N-MOS, 1V, 3-terminal | 1V | Standard | 3-pin (D,G,S) — body tied |
| `nmos1v_hvt` | N-MOS, 1V, High-Vt | 1V | High (low leakage) | 4-pin |
| `nmos1v_hvt_3` | N-MOS, 1V, High-Vt, 3-term | 1V | High | 3-pin |
| `nmos1v_lvt` | N-MOS, 1V, Low-Vt | 1V | Low (fast) | 4-pin |
| `nmos1v_lvt_3` | N-MOS, 1V, Low-Vt, 3-term | 1V | Low | 3-pin |
| `nmos1v_nat` | N-MOS, 1V, Native (zero-Vt) | 1V | ~0V (native) | 4-pin |
| `nmos1v_nat_3` | N-MOS, 1V, Native, 3-term | 1V | ~0V | 3-pin |
| `nmos2v` | N-MOS, 2 Volt (I/O) | 2V (thick oxide) | Standard | 4-pin |
| `nmos2v_3` | N-MOS, 2V, 3-terminal | 2V | Standard | 3-pin |
| `nmos2v_nat` | N-MOS, 2V, Native | 2V | ~0V | 4-pin |
| `nmos2v_nat_3` | N-MOS, 2V, Native, 3-term | 2V | ~0V | 3-pin |

### How to read the name:
```
nmos1v_hvt_3
 │  │   │   │
 │  │   │   └── _3 = 3-terminal (body tied to source)
 │  │   └────── _hvt = High Threshold Voltage
 │  └────────── 1v = 1 Volt (core device, thin oxide)
 └───────────── nmos = N-channel MOSFET
```

### What do the suffixes mean?
- **No suffix** = Standard threshold voltage (balanced speed & leakage)
- **`_hvt`** = High Vt → slower but very low leakage power (good for sleep modes)
- **`_lvt`** = Low Vt → faster but more leakage (good for speed-critical paths)
- **`_nat`** = Native/Zero Vt → threshold ≈ 0V (used in special analog circuits)
- **`_3`** = Body/Bulk tied to Source internally → only 3 pins instead of 4
- **`1v`** = Core transistor (thin gate oxide, works at ~1V)
- **`2v`** = I/O transistor (thick gate oxide, works at ~2V, for external signals)

---

## 🔴 GROUP 2: PMOS Transistors (8 folders)

Same idea as NMOS but **P-channel** (complementary to NMOS — together they make CMOS).

| Folder | Voltage | Threshold | Terminals |
|--------|---------|-----------|-----------|
| `pmos1v` | 1V | Standard | 4-pin |
| `pmos1v_3` | 1V | Standard | 3-pin |
| `pmos1v_hvt` | 1V | High | 4-pin |
| `pmos1v_hvt_3` | 1V | High | 3-pin |
| `pmos1v_lvt` | 1V | Low | 4-pin |
| `pmos1v_lvt_3` | 1V | Low | 3-pin |
| `pmos2v` | 2V | Standard | 4-pin |
| `pmos2v_3` | 2V | Standard | 3-pin |

> ⚠️ Notice: PMOS has NO `_nat` or `_lvt` for 2V — fewer variants than NMOS.

---

## 📻 GROUP 3: RF MOSFETs (2 folders)

For **Radio Frequency** (high-speed wireless) circuit design.

| Folder | Meaning |
|--------|---------|
| `qnmos1v` | Quasi-static N-MOSFET (has extra RF parasitic model) |
| `qpmos1v` | Quasi-static P-MOSFET (has extra RF parasitic model) |

---

## ⚡ GROUP 4: Diodes (10 folders)

PN junction diodes — used for ESD protection, voltage references, etc.

| Folder | Type | Voltage | Well Type |
|--------|------|---------|-----------|
| `ndio` | N-diode (N+/P-well) | 1V | Standard |
| `ndio_hvt` | N-diode | 1V | High-Vt well |
| `ndio_lvt` | N-diode | 1V | Low-Vt well |
| `ndio_nvt` | N-diode | 1V | Native-Vt well |
| `ndio_2v` | N-diode | 2V | Standard |
| `ndio_2v_nvt` | N-diode | 2V | Native-Vt well |
| `pdio` | P-diode (P+/N-well) | 1V | Standard |
| `pdio_hvt` | P-diode | 1V | High-Vt well |
| `pdio_lvt` | P-diode | 1V | Low-Vt well |
| `pdio_2v` | P-diode | 2V | Standard |

---

## 🔧 GROUP 5: Resistors — BIGGEST group! (30 folders)

### 5A. Metal Resistors (11 folders)
Simple — one for each metal layer:

| Folder | Meaning |
|--------|---------|
| `resm1` | Resistor on Metal-1 layer |
| `resm2` | Resistor on Metal-2 layer |
| `resm3` | Resistor on Metal-3 |
| ... | ... |
| `resm11` | Resistor on Metal-11 (top metal) |

> Metal resistors have LOW resistance. Used when you need a small R value.

### 5B. Diffusion Resistors (8 folders)

Made from doped silicon (diffusion region). Higher resistance than metal.

| Folder | Decode | Silicided? | Doping | Terminals |
|--------|--------|------------|--------|-----------|
| `ressndiff` | **res** + **s**(silicided) + **n**(N-type) + **diff**(diffusion) | ✅ Yes | N | 3-pin |
| `ressndiff_2` | same + **_2** | ✅ Yes | N | 2-pin |
| `resnsndiff` | **res** + **ns**(non-silicided) + **n** + **diff** | ❌ No | N | 3-pin |
| `resnsndiff_2` | same + **_2** | ❌ No | N | 2-pin |
| `resspdiff` | silicided + P-type + diffusion | ✅ Yes | P | 3-pin |
| `resspdiff_2` | same, 2-terminal | ✅ Yes | P | 2-pin |
| `resnspdiff` | non-silicided + P-type + diffusion | ❌ No | P | 3-pin |
| `resnspdiff_2` | same, 2-terminal | ❌ No | P | 2-pin |

### 5C. Poly Resistors (8 folders)

Made from polysilicon. Very common in analog circuits.

| Folder | Silicided? | Doping | Terminals |
|--------|------------|--------|-----------|
| `ressnpoly` | ✅ Yes | N-poly | 3-pin |
| `ressnpoly_2` | ✅ Yes | N-poly | 2-pin |
| `resnsnpoly` | ❌ No | N-poly | 3-pin |
| `resnsnpoly_2` | ❌ No | N-poly | 2-pin |
| `ressppoly` | ✅ Yes | P-poly | 3-pin |
| `ressppoly_2` | ✅ Yes | P-poly | 2-pin |
| `resnsppoly` | ❌ No | P-poly | 3-pin |
| `resnsppoly_2` | ❌ No | P-poly | 2-pin |

### 5D. N-Well Resistors (4 folders)

Made from N-Well region. Very high resistance.

| Folder | Isolation Type | Terminals |
|--------|---------------|-----------|
| `resnwoxide` | Oxide-isolated | 3-pin |
| `resnwoxide_2` | Oxide-isolated | 2-pin |
| `resnwsti` | STI-isolated (Shallow Trench) | 3-pin |
| `resnwsti_2` | STI-isolated | 2-pin |

### 5E. Primitive/Ideal Resistors (4 folders)

Not real physical resistors — just **ideal models** for simulation.

| Folder | Meaning |
|--------|---------|
| `primRes2` | Ideal 2-terminal resistor |
| `primRes3` | Ideal 3-terminal resistor (with body) |
| `primRes3_inh_n` | Ideal 3-terminal, N-type inhibit |
| `primRes3_inh_p` | Ideal 3-terminal, P-type inhibit |

### Resistor Naming Cheat Sheet:
```
resnsndiff_2
│  ││ │     │
│  ││ │     └── _2 = 2-terminal (no body tap)
│  ││ └──────── diff = diffusion material
│  │└────────── n = N-type doping  
│  └─────────── ns = Non-Silicided (high R)
└────────────── res = resistor

Key:  s = silicided (low R)     ns = non-silicided (high R)
      n = N-type doping          p = P-type doping
      diff = diffusion           poly = polysilicon
      _2 = 2-terminal           (no _2) = 3-terminal
```

---

## 🔋 GROUP 6: Capacitors (5 folders)

| Folder | Type | Meaning |
|--------|------|---------|
| `mimcap` | MIM Cap | Metal-Insulator-Metal (best for analog, precise) |
| `nmoscap1v` | MOS Cap | N-MOS gate capacitor, 1V |
| `nmoscap2v` | MOS Cap | N-MOS gate capacitor, 2V |
| `pmoscap1v` | MOS Cap | P-MOS gate capacitor, 1V |
| `pmoscap2v` | MOS Cap | P-MOS gate capacitor, 2V |

---

## 🔺 GROUP 7: BJT Transistors (6 folders)

Bipolar Junction Transistors — used in analog/RF circuits.

| Folder | Type | Size |
|--------|------|------|
| `npn2` | NPN BJT | Small (emitter ×2) |
| `npn5` | NPN BJT | Medium (emitter ×5) |
| `npn10` | NPN BJT | Large (emitter ×10) |
| `vpnp2` | Vertical PNP BJT | Small |
| `vpnp5` | Vertical PNP BJT | Medium |
| `vpnp10` | Vertical PNP BJT | Large |

> Number = emitter size multiplier. Bigger = more current capability.

---

## 🌀 GROUP 8: Inductors (12 folders)

Spiral inductors — used in RF circuits (filters, oscillators).

| Folder | Type | Width | Crossing Style |
|--------|------|-------|---------------|
| `ind_a` | **A**symmetric | — | — |
| `ind_s` | **S**ymmetric | — | — |
| `ind_s_w1_cross` | Symmetric | Width-1 | Cross-under |
| `ind_s_w1_rcross` | Symmetric | Width-1 | Reverse-cross |
| `ind_s_w2_cross` | Symmetric | Width-2 | Cross-under |
| `ind_s_w2_rcross` | Symmetric | Width-2 | Reverse-cross |
| `ind_s_w3_cross` | Symmetric | Width-3 | Cross-under |
| `ind_s_w3_rcross` | Symmetric | Width-3 | Reverse-cross |
| `ind_s_w4_cross` | Symmetric | Width-4 | Cross-under |
| `ind_s_w4_rcross` | Symmetric | Width-4 | Reverse-cross |
| `ind_s_w5_cross` | Symmetric | Width-5 | Cross-under |
| `ind_s_w5_rcross` | Symmetric | Width-5 | Reverse-cross |

> **cross vs rcross**: How the center-tap wire crosses under the spiral. Affects parasitic L and R.

---

## 🛡️ GROUP 9: Guard Rings (2 folders)

Protective rings placed around devices to prevent noise/latchup.

| Folder | Meaning |
|--------|---------|
| `nring` | N-type guard ring (surrounds P-devices) |
| `pring` | P-type guard ring (surrounds N-devices) |

---

## ✅ DEVICE FOLDER SUMMARY TABLE

| Category | Count | Folders |
|----------|-------|---------|
| NMOS Transistors | 12 | `nmos1v`, `nmos1v_3`, `nmos1v_hvt`, `nmos1v_hvt_3`, `nmos1v_lvt`, `nmos1v_lvt_3`, `nmos1v_nat`, `nmos1v_nat_3`, `nmos2v`, `nmos2v_3`, `nmos2v_nat`, `nmos2v_nat_3` |
| PMOS Transistors | 8 | `pmos1v`, `pmos1v_3`, `pmos1v_hvt`, `pmos1v_hvt_3`, `pmos1v_lvt`, `pmos1v_lvt_3`, `pmos2v`, `pmos2v_3` |
| RF MOSFETs | 2 | `qnmos1v`, `qpmos1v` |
| Diodes | 10 | `ndio`, `ndio_hvt`, `ndio_lvt`, `ndio_nvt`, `ndio_2v`, `ndio_2v_nvt`, `pdio`, `pdio_hvt`, `pdio_lvt`, `pdio_2v` |
| Resistors | 35 | `resm1`–`resm11`, `ressndiff`(×2), `resnsndiff`(×2), `resspdiff`(×2), `resnspdiff`(×2), `ressnpoly`(×2), `resnsnpoly`(×2), `ressppoly`(×2), `resnsppoly`(×2), `resnwoxide`(×2), `resnwsti`(×2), `primRes2`, `primRes3`, `primRes3_inh_n`, `primRes3_inh_p` |
| Capacitors | 5 | `mimcap`, `nmoscap1v`, `nmoscap2v`, `pmoscap1v`, `pmoscap2v` |
| BJTs | 6 | `npn2`, `npn5`, `npn10`, `vpnp2`, `vpnp5`, `vpnp10` |
| Inductors | 12 | `ind_a`, `ind_s`, `ind_s_w1_cross`, `ind_s_w1_rcross`, ... `ind_s_w5_rcross` |
| Guard Rings | 2 | `nring`, `pring` |
| **TOTAL** | **92** | |

> Plus 1 hidden folder: `.cadence` (internal Cadence metadata) = **93 total**

---
---

# PART 2: THE 35 FILES (What each file does)

---

## 📜 SKILL Scripts (.il files) — The "Brain" of the PDK

These are programs written in **SKILL language** that automate PDK behavior inside Cadence Virtuoso.

| File | What it does (simple) |
|------|----------------------|
| `libInit.il` | **MAIN STARTUP SCRIPT** — Runs when you open this library. Loads everything else. |
| `gpdk045_PDKRegistrations.il` | Registers all devices with Cadence tools (tells Cadence "here are my transistors, resistors, etc.") |
| `gpdk045_ModelMgmt.il` | Manages SPICE model files — which model to use for which simulator corner |
| `gpdk045_customFilter.il` | Controls which parameters show up in the property editor (hides irrelevant params) |
| `libInitCustomExit.il` | Post-initialization setup — sets default snap spacing, loads models, prints PDK version |
| `libInitCktPro.il` | Empty placeholder (reserved for Circuit Prospector tool) |
| `loadCxt.ile` | Encrypted loader — loads the compiled `.cxt` binary files |

---

## 📦 Compiled Binary Files (.cxt) — Pre-compiled SKILL

| File | What it is |
|------|-----------|
| `gpdk045.cxt` | Compiled PDK code (32-bit Cadence) — **NOT readable**, binary |
| `gpdk04564bit.cxt` | Same but for 64-bit Cadence |
| `pdkUtils.cxt` | Compiled utility functions (32-bit) |
| `pdkUtils64bit.cxt` | Same for 64-bit |

> You CAN'T read .cxt files — they're compiled. Read the .il files instead.

---

## 🏭 Technology Files — Define the 45nm Process

| File | What it defines |
|------|----------------|
| `tech_gpdk045.tf` | **THE BIG ONE** — All 57 layers, design rules (min width, spacing), metal stack (11 metals), manufacturing grid (5nm). This IS the 45nm process. |
| `tech.db` | Same info but compiled binary (faster loading) |
| `display.drf` | How each layer LOOKS — colors, fill patterns, line styles in the layout editor |
| `gpdk045.layermap` | Maps layer names → GDS numbers for tape-out (e.g., Metal1 = GDS layer 7) |

---

## ✅ Verification Rule Files — Check Your Design

| File | What it checks |
|------|---------------|
| `assuraDRC.rul` | **DRC rules** — "Is your layout manufacturable?" (min width, spacing, enclosure...) |
| `divaLVS.rul` | **LVS rules** — "Does your layout match your schematic?" |
| `divaEXT.rul` | **Extraction rules** — "What are the parasitic R and C in your layout?" |

---

## 📋 Category Files (.Cat) — Browser Menu

These create the **component browser menu** in Virtuoso (like a folder tree to pick devices):

| File | Shows in browser as |
|------|-------------------|
| `gpdk045.TopCat` | Root menu (top level) |
| `mos.Cat` | "MOSFETs" category (20 devices) |
| `resistors.Cat` | "Resistors" category (30+ devices) |
| `cap.Cat` | "Capacitors" category (1 device: mimcap) |
| `diode.Cat` | "Diodes" category (10 devices) |
| `bipolar.Cat` | "BJTs" category (6 devices) |
| `ind.Cat` | "Inductors" category (2 main devices) |
| `moscap.Cat` | "MOS Capacitors" (4 devices) |
| `primitives.Cat` | "Primitive Resistors" (4 devices) |
| `diffusion.Cat` | Sub-menu under Resistors → Diffusion type |
| `poly.Cat` | Sub-menu under Resistors → Poly type |
| `metal.Cat` | Sub-menu under Resistors → Metal type |
| `nwell.Cat` | Sub-menu under Resistors → N-Well type |

---

## 📄 Other Config Files

| File | Purpose |
|------|---------|
| `cdsinfo.tag` | Marks this folder as a valid Cadence library |
| `pdk.dat` | PDK metadata (binary, version info) |
| `data.dm` | Data management file |
| `.oalib` | OpenAccess library marker (XML) |

---
---

# PART 3: INSIDE EACH DEVICE FOLDER

Every device folder (like `nmos1v/`) has the **same structure** — each subfolder is a different "view" of the same device:

```
nmos1v/                     ← One device = one "cell"
│
├── symbol/                 ← 📐 SCHEMATIC SYMBOL — the icon you drag into your circuit
│   ├── symbol.oa           ←    (OpenAccess binary data)
│   ├── master.tag          ←    (points to the master file)
│   └── thumbnail_128x128.png ←  (preview image)
│
├── layout/                 ← 🏗️ PHYSICAL LAYOUT — the actual silicon shapes
│   ├── layout.oa           ←    (polygons, metals, diffusions)
│   └── master.tag
│
├── ivpcell/                ← ⚙️ PARAMETERIZED CELL (Pcell) — auto-generates layout
│   ├── layout.oa           ←    based on your W, L, fingers parameters
│   └── master.tag
│
├── spectre/                ← 🔬 SPECTRE MODEL LINK — connects to SPICE model
│   ├── symbol.oa           ←    for Spectre simulator
│   └── master.tag
│
├── hspiceD/                ← 🔬 HSPICE MODEL LINK — for HSPICE simulator
│   ├── symbol.oa
│   └── master.tag
│
├── auCdl/                  ← 📝 CDL NETLIST — text netlist for LVS checking
│   ├── symbol.oa
│   └── master.tag
│
├── auLvs/                  ← 📝 LVS NETLIST — extracted netlist for verification
│   ├── symbol.oa
│   └── master.tag
│
├── data.dm                 ← Cell-level data management
└── pdk.dat                 ← Cell-level PDK metadata
```

### What are "Views"?
Think of it like looking at the SAME transistor from different angles:
- **symbol** = How it looks in a circuit diagram (schematic)
- **layout** = How it looks on the actual silicon chip
- **spectre** = The math model for simulating it
- **auCdl** = The text description for verification

---

# QUICK REFERENCE: Name Decoder

```
┌─────────────────────────────────────────────────┐
│           GPDK045 NAMING CHEAT SHEET            │
├─────────────────────────────────────────────────┤
│                                                 │
│  PREFIXES:                                      │
│    n = N-type        p = P-type                 │
│    q = quasi-static (RF)                        │
│    v = vertical (for PNP)                       │
│    res = resistor    ind = inductor             │
│    prim = primitive/ideal                       │
│                                                 │
│  VOLTAGE:                                       │
│    1v = Core (1 Volt, thin oxide)               │
│    2v = I/O (2 Volt, thick oxide)               │
│                                                 │
│  THRESHOLD:                                     │
│    (none) = Standard Vt                         │
│    _hvt = High Vt (low leakage, slow)           │
│    _lvt = Low Vt (fast, leaky)                  │
│    _nat/_nvt = Native/Zero Vt                   │
│                                                 │
│  TERMINALS:                                     │
│    (none) = 4-terminal (D,G,S,Body) for MOS     │
│           = 3-terminal for resistors            │
│    _3 = 3-terminal MOS (body tied)              │
│    _2 = 2-terminal resistor (no body)           │
│                                                 │
│  RESISTOR MATERIAL:                             │
│    diff = diffusion    poly = polysilicon        │
│    m1-m11 = metal      nwoxide/nwsti = N-well   │
│    s = silicided (low R)                        │
│    ns = non-silicided (high R)                  │
│                                                 │
│  INDUCTOR:                                      │
│    _a = asymmetric    _s = symmetric            │
│    _w1-w5 = width variant                       │
│    _cross = cross-under  _rcross = reverse      │
│                                                 │
│  BJT:                                           │
│    npn = NPN BJT      vpnp = Vertical PNP       │
│    2/5/10 = emitter size variant                │
│                                                 │
└─────────────────────────────────────────────────┘
```
