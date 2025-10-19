## Project‑Level Overview  

| Goal | What you need to deliver | Why it matters |
|------|-------------------------|----------------|
| **Synthetic “circadian‑sedation”** – a home‑use device that gently nudges a person into the right sleep stage using light, temperature, mild airflow, and haptic cues. | • A **hardware platform** that can sense brain & cardiac state (EEG/HRV) and drive actuators (LEDs, thermoelectric heater/cooler, low‑pressure blower). <br>• A **software stack** that (i) guarantees safety (no photic‑seizure risk, no toxic‑gas exposure), (ii) learns each user’s “Rest Equation” (objective ↔ subjective), and (iii) closes the loop in real‑time. | The device can only be used outside a clinic if **risk is quantified, mitigated, and documented** (IEC‑60601‑1 / ISO 14971). A clear engineering plan lets you move from “idea” to a **regulation‑ready prototype**. |

Below is a **step‑by‑step research & development plan** that directly answers the three practical items you listed:

1. **Chemical / gas safety vetting (software‑first)**
2. **RAS / sleep‑stage sensor validation (hardware‑first)**
3. **Energy‑budget calculation (systems‑engineering)**  

Each section contains:

* **What you must decide**
* **Concrete actions (including code snippets)**
* **Deliverables that you can checkpoint**
* **Safety / regulatory notes**
* **Estimated cost & time**

---

## 1️⃣ Chemical / Gas Safety Vetting – “Software‑First”  

### 1.1 What you need to know  

| Question | Why it matters |
|----------|----------------|
| Which gases / liquids will ever contact the user’s airway / skin? | Toxicity, flammability, and re‑activity are regulated (OSHA, FDA 510(k) for “medical gases”). |
| Are the containment materials (acrylic, silicone, PTFE, stainless steel) compatible? | Incompatible combos can generate hazardous by‑products (e.g., peroxide formation). |
| What are the **maximum exposure limits** for each component? | Must stay below TLV‑TWA / PEL (e.g., O₂ > 23 % → fire risk, CO₂ > 5 % → hypercapnia). |
| How will you *monitor* the gas mixture in‑situ? | Redundancy (dual sensors) is required for any device that delivers active gases. |

### 1.2 Tool‑chain for a **virtual safety screen**  

| Tool | What it gives you | Quick start |
|------|------------------|-------------|
| **PubChem / ChemIDplus API** | Hazard classifications (GHS, OSHA, NFPA), physical properties, solubility. | `requests.get("https://pubchem.ncbi.nlm.nih.gov/rest/pug/compound/name/oxygen/property/...")` |
| **RDKit (Python)** | In‑silico prediction of reactivity, logP, water‑solubility, flash point. | `from rdkit import Chem` |
| **ECHA / SDS‑Net** (EU) | Official SDSs for commercial reagents. | Manual download, parse with `pdfminer`. |
| **Open‑source chemical compatibility matrix** (e.g., **ChemSafety** repo) | Lists compatible material‑to‑chemical pairs. | Clone and query a JSON file. |

### 1.3 Minimal‑Viable Safety Script (Python 3)

```python
# safety_screen.py
import json, requests, sys
from rdkit import Chem
from rdkit.Chem import Descriptors

# ---- USER INPUT ----
# List of candidate gases / liquids (CAS numbers or names)
candidates = [
    {"name": "Oxygen",      "cas": "7782-44-7"},
    {"name": "Carbon Dioxide", "cas": "124-38-9"},
    {"name": "Xenon",      "cas": "10028-02-9"},
    {"name": "Nitrogen",   "cas": "7727-37-9"},
    {"name": "Nitrous Oxide", "cas": "10024-97-2"},
]

# List of enclosure materials you plan to use
materials = ["Acrylic", "Silicone", "PTFE", "Stainless Steel"]

# --------------------
def get_pubchem_props(cas):
    url = f"https://pubchem.ncbi.nlm.nih.gov/rest/pug/compound/cid/{cas}/property/\
MolecularWeight,FlashPoint,BoilingPoint,IUPACName/JSON"
    try:
        r = requests.get(url, timeout=10)
        r.raise_for_status()
        return r.json()["PropertyTable"]["Properties"][0]
    except Exception as e:
        print(f"PubChem fetch error for {cas}: {e}")
        return {}

def rdkit_props(smiles):
    mol = Chem.MolFromSmiles(smiles)
    if not mol:
        return {}
    return {
        "logP": Descriptors.MolLogP(mol),
        "TPSA": Descriptors.TPSA(mol),
        "HBD": Descriptors.NumHDonors(mol),
        "HBA": Descriptors.NumHBonds(mol)
    }

def load_compat_matrix():
    # Example matrix from https://github.com/chemistry/chemSafety
    with open("compatibility_matrix.json") as f:
        return json.load(f)

def check_material_compat(gas_name, material, compat_matrix):
    key = f"{gas_name.lower()}_{material.lower()}"
    return compat_matrix.get(key, "unknown")

def main():
    compat = load_compat_matrix()
    report = []
    for gas in candidates:
        prop = get_pubchem_props(gas["cas"])
        # Add any manually known SMILES (for liquids) – here we just skip
        comp_entry = {"name": gas["name"], "CAS": gas["cas"],
                      "MW": prop.get("MolecularWeight"),
                      "FlashPoint": prop.get("FlashPoint"),
                      "BoilingPt": prop.get("BoilingPoint")}
        # Material compatibility
        mat_ok = {}
        for mat in materials:
            mat_ok[mat] = check_material_compat(gas["name"], mat, compat)
        comp_entry["material_compat"] = mat_ok
        # Simple hazard flag
        comp_entry["hazard"] = "high" if (comp_entry["FlashPoint"] and comp_entry["FlashPoint"] <= 30) else "low"
        report.append(comp_entry)

    # Export to JSON for later review
    with open("gas_safety_report.json", "w") as out:
        json.dump(report, out, indent=2)
    print("Safety report written to gas_safety_report.json")

if __name__ == "__main__":
    main()
```

**What this does**

* Pulls basic physical data from PubChem (MW, flash point, boiling point).  
* Reads a **compatibility matrix** (you create one or use an existing JSON) that maps each gas to each enclosure material (e.g., “oxygen‑acrylic”: “incompatible”).  
* Flags any **flammable gas** (flash point ≤ 30 °C) as a *high‑risk* candidate.  

**Deliverable:** `gas_safety_report.json` – a concise **Go/No‑Go list** with an attached “risk score” (0‑10). Use it to decide which gases you will purchase for bench testing.  

### 1.4 Recommended “Safe‑First” Gas Set  

| Gas | Typical use | Safety rating (from script) | Reason to keep |
|-----|--------------|----------------------------|----------------|
| **Medical‑grade Air** (21 % O₂, <0.1 % CO₂) | Baseline breathing | Low (no reactivity) | You already have it – no extra hardware. |
| **Enriched O₂ (27 %–30 %)** | Short‑duration (≤30 min) to increase SpO₂ for low‑altitude users | Medium (fire risk ↑) – **needs spark‑free electronics** | Proven to improve HRV if used carefully. |
| **CO₂ (0.5 %–2 %)** | Mild respiratory drive modulator (stimulates breathing depth) | Low‑Medium (hypercapnia >5 % is unsafe) | Useful for “active respiration” mode. |
| **Nitrogen (balance gas)** | Inert filler / safety buffer | Low | Cheap, non‑reactive, helps keep O₂ fraction under fire limits. |
| **Xenon (≤0.5 %)** | Experimental neuro‑protective gas (high density, low metabolism) | High (cost + scarce + limited safety data) | **Skip for MVP** – keep as “future research”. |

> **Rule of thumb:** **Never exceed** → O₂ ≤ 30 % *and* any spark source < 0 V; CO₂ ≤ 5 % (TLV‑TWA 5 %); maintain **continuous gas‑sensor monitoring** (dual electrochemical sensors with fail‑safe shutdown).

### 1.5 Documentation & Compliance  

* **Create a “Chemical Safety Dossier”** (PDF) containing:  
  - The script output.  
  - SDS files for each selected gas.  
  - Material‑compatibility matrix source.  
  - Risk‑assessment table (ISO 14971 style).  
* **Assign a “Safety Engineer”** (could be you) who signs off **before any physical gas circuit is assembled**.  
* **Regulatory path:** In the US, if you only *monitor* gases (no therapeutic claim), the device can stay in the “General Wellness” class (FDA 2022 guidance). Once you claim *physiological benefit* (e.g., “improves HRV”), you’ll need a 510(k) – start the pre‑market plan **now**.

---

## 2️⃣ RAS / Sleep‑Stage Sensor Validation – “Hardware‑First”

### 2.1 Why EEG + HRV + Light is the Minimum Viable “Brain‑State” Stack  

| Sensor | What it tells you | Typical commercial accuracy | Cost (USD) |
|--------|-------------------|----------------------------|------------|
| **EEG (OpenBCI‑Cyton or Daisy)** | Cortical oscillations → stage (Δ, θ, α, β, γ) | ±0.5 s epoch alignment vs. clinical PSG (when properly referenced) | $350–$500 |
| **PPG/HRV (MAX30102 or integrated wrist sensor)** | Heart‑rate variability (HF/LF power) – strong correlate of autonomic state & NREM depth | ±5 ms R‑R interval precision (good for HRV) | $10–$30 |
| **Accelerometer (MPU‑6050/ICM‑20948)** | Body motion → wake vs. sleep, micro‑arousals | ±0.02 g, good for actigraphy | $5 |
| **Ambient Light Sensor (TSL2591)** | Environmental illuminance → verify that your own light stimulus is dominant | <1 lux resolution | $4 |

> **Why you need **both** EEG *and* HRV** – EEG alone can miss subtle autonomic changes; HRV adds a robust peripheral readout that helps the ML model resolve REM vs. NREM‑2 when the EEG signal is noisy (e.g., movement artefacts).

### 2.2 Hardware Architecture

```
[User] <---> [BLE / Wi‑Fi] <---> [ESP32‑S3] <---> [OpenBCI Cyton (8‑ch) via SPI]
      |                                             |
   (Power)                                      (Analog Front‑End – 24‑bit ADS1299)
      |                                             |
    +5V/3.3V <--- DC‑DC buck (12V→5V) <--- Li‑Ion Battery (3.7V, 2Ah) 
```

**Key design notes**

* **Separate analog ground** for the EEG front‑end (shielded cable, star‑ground) to keep PWM‑induced noise out of the brain signals.  
* **Low‑pass filter** before the ADC on the ESP32: 0–45 Hz, 2nd‑order Butterworth (cut‑off = 45 Hz) – removes PWM carrier (≥200 Hz).  
* **Power sequencing** – power up EEG board *after* LED drivers are up, then wait 200 ms before sampling to allow settling.  
* **Safety isolation** – use **galvanic isolation** (digital isolator, e.g., ADuM1250) on the USB / BLE line if you ever plug the device into a mains‑powered charger.

### 2.3 Firmware Skeleton (C/C++ on ESP32‑S3)

```cpp
// main.cpp (simplified)
#include <Arduino.h>
#include <BLEDevice.h>
#include <BLEServer.h>
#include <Wire.h>
#include "MAX30102.h"      // from SparkFun library
#include "MPU6050.h"
#include "OpenBCI.h"        // wrapper for ADS1299 SPI

// ----- GLOBAL OBJECTS -----
MAX30102 ppg;
MPU6050 accel;
OpenBCI eeg(8);           // 8‑channel board
BLEServer* pServer = nullptr;

// ----- CONFIG -----
constexpr uint32_t SAMPLE_RATE_EEG = 250;   // Hz (ADS1299 default)
constexpr uint32_t SAMPLE_RATE_PPG = 100;   // Hz
constexpr uint32_t SAMPLE_RATE_ACC = 50;    // Hz

void setup() {
  Serial.begin(115200);
  // ----- Init sensors -----
  Wire.begin();
  ppg.begin();
  accel.initialize();
  eeg.begin(SAMPLE_RATE_EEG);
  
  // ----- BLE for telemetry -----
  BLEDevice::init("SleepBox");
  pServer = BLEDevice::createServer();
  // ... set up services (EEG, HRV, ACC, Status) ...

  // ----- Timer interrupts for precise sampling -----
  timerBegin(0, 80, true); // 80MHz /80 = 1MHz base
  timerAlarmWrite(0, 1000000 / SAMPLE_RATE_EEG, true);
  timerAlarmEnable(0);
}

volatile bool eegFlag = false;
void IRAM_ATTR onEegTimer() {
  eegFlag = true;
}

void loop() {
  // ----- EEG Sampling -----
  if (eegFlag) {
    eegFlag = false;
    int32_t frame[8];
    eeg.readData(frame);
    // send via BLE or store in circular buffer
  }

  // ----- PPG + HRV (every 10 ms) -----
  static uint32_t ppgLast = 0;
  if (millis() - ppgLast >= 10) {
    ppgLast = millis();
    uint32_t ir, red;
    ppg.readIR(ir);
    ppg.readRed(red);
    // Compute HRV (R‑R intervals) in next loop
  }

  // ----- Accelerometer (every 20 ms) -----
  static uint32_t accLast = 0;
  if (millis() - accLast >= 20) {
    accLast = millis();
    int16_t ax, ay, az;
    accel.getAcceleration(&ax, &ay, &az);
    // feed to sleep‑stage detector
  }
}
```

*The code above gives you a **real‑time data pipeline** that can be expanded to push raw packets to a companion app (Android/iOS) where the *machine‑learning* inference lives (see Section 3).*

### 2.4 Validation Protocol – Getting **Objective** Ground Truth

| Step | Description | Acceptance Criteria |
|------|-------------|----------------------|
| **A. Bench‑level noise check** | Record EEG with LEDs OFF, then with LEDs ON (max PWM, 500 Hz). Compute **Signal‑to‑Noise Ratio (SNR)** in the 0.5–30 Hz band. | SNR ≥ 10 dB after filtering (must meet PSG standards). |
| **B. Lab‐side comparison** | Recruit **5 healthy volunteers**; run both your prototype & a **clinical PSG system** (e.g., Natus or Compumedics) for a full night. | Stage‑by‑stage agreement **≥ 80 %** (Cohen’s κ > 0.6). |
| **C. Real‑time latency test** | Trigger a known stimulus (e.g., 2 s flashing LED) while recording EEG; verify detection latency < 200 ms. | Latency ≤ 150 ms for R‑peak detection & stage transition. |
| **D. Safety‐check** | Verify all high‑voltage lines (≥ 12 V to LEDs) are **isolated** from the EEG ground; run a **IEC‑60601‑1** “leakage current” test (≤ 10 µA). | Passes test → proceed to human trials. |

**Deliverable:** A **Validation Report** (PDF) with raw data plots, confusion matrix, and a signed safety checklist.

### 2.5 Software‑Side – Real‑Time Stage Estimation

**Model choice for MVP:** A **Lightweight Gradient‑Boosted Decision Tree (GBDT)** (e.g., XGBoost with `max_depth=4`) or a **tiny 1‑D CNN** (≤ 10 k parameters). Both run on the ESP32‑S3 **(if you offload inference to the companion phone, you can use a 200 KB TensorFlow‑Lite model).**

**Feature set (per 30‑s epoch)**

| Feature | Source | Typical range |
|---------|--------|---------------|
| **Delta power (0.5‑4 Hz)** | EEG (PSD) | 0‑200 µV² |
| **Theta power (4‑8 Hz)** | EEG | 0‑150 µV² |
| **Alpha power (8‑12 Hz)** | EEG | 0‑120 µV² |
| **Spindle density** | EEG (12‑15 Hz bursts) | 0‑15 per min |
| **HRV HF power** | HRV (FFT of R‑R series) | 0‑1 s² |
| **Accelerometer RMS** | Accel | 0‑0.2 g |
| **Ambient lux** | Light sensor | 0‑500 lux |
| **CO₂ %** | Gas sensor (if used) | 0‑5 % |

**Training pipeline (offline on a laptop)**

1. **Collect** synchronized data + **subjective rest score** (1‑10) after each night.  
2. **Label** each epoch with the *stage* (N1‑N3, REM, Wake) using the PSG as ground truth.  
3. **Fit** the model to predict stage **and** a *continuous Rest‑Score* (multi‑task).  
4. **Export** the model to *TensorFlow‑Lite* (`tflite_converter`) or *XGBoost* (`model.save_model`).  

**Inference Loop (on ESP32 or phone)**

```python
# pseudo‑code, run on phone (Python/Kivy) for clarity
import numpy as np, tensorflow as tf

model = tf.lite.Interpreter(model_path="sleep_stage.tflite")
model.allocate_tensors()
input_idx = model.get_input_details()[0]["index"]
output_idx = model.get_output_details()[0]["index"]

def infer(features):
    model.set_tensor(input_idx, np.expand_dims(features.astype(np.float32), axis=0))
    model.invoke()
    out = model.get_tensor(output_idx)   # [stage probs, rest‑score]
    return out
```

**Result:** The controller receives a **probability distribution** over stages. It can then decide (via a simple rule‑based policy or a more advanced RL policy) what **stimulus** to issue next (e.g., increase blue light by 5 % if REM probability stays < 0.2 while HRV HF power is high).

### 2.6 Seizure‑Risk Mitigation (Light)

| Risk | Threshold | Design Action |
|------|-----------|---------------|
| **Photically‑induced seizures** (flashing ≤ 3 Hz) | No single flashes > 3 Hz; no luminance > 400 cd/m² for any flash > 3 Hz | - **PWM frequency ≥ 200 Hz** (non‑visible flicker). <br> - **Gradual ramps** (≤ 10 % intensity change per second). |
| **Blue‑light over‑exposure** (melatonin suppression) | ≤ 30 µW/cm² blue (460 nm) for ≤ 30 min before bedtime | - Use **spectrally calibrated LED** (CCT 2700 K for “evening”; 6500 K for “morning”). <br> - **Real‑time sensor** (TSL2591) to cap output. |
| **Heat buildup on skin** (LED housing) | Surface temperature ≤ 38 °C | - Include **thermal sensor** (PTC) with firmware shutdown if > 38 °C. |
| **Electrical safety** | Leakage ≤ 10 µA (IEC 60601‑1) | - Use **isolated power** for LED driver; add **polyfuse** (500 mA) and **TVS diode** for surge protection. |

### 2.7 Documentation & Compliance (Mini‑Dossier)

* **Block diagram** (incl. safety isolation).  
* **Bill of Materials (BOM)** with part numbers, compliance tags (e.g., CE‑marked LED driver, RoHS‑compliant PCB).  
* **Risk‑Management File** (ISO 14971): hazard → severity → probability → mitigation.  
* **Software‑Lifecycle Document** (IEC 62304): design, verification, validation.  

**Deliverable:** `SleepBox_Hardware_Validation_Package.zip`

---

## 3️⃣ Energy‑Budget Calculation – “Systems Engineering”

### 3.1 List of Core Power‑Hungry Sub‑systems  

| Sub‑system | Typical voltage | Typical current (peak) | Duty cycle | Avg. Power |
|------------|----------------|------------------------|------------|------------|
| **LED array (white+blue, 2 W total)** | 12 V | 0.17 A | 100 % (continuous) | 2 W |
| **Thermoelectric Peltier (optional temp control)** | 12 V | 0.5 A (max) | 30 % (when active) | 1.8 W |
| **Microcontroller (ESP32‑S3)** | 3.3 V (via LDO) | 250 mA (max) | 100 % | 0.8 W |
| **OpenBCI ADS1299 board** | 5 V | 150 mA (sampling) | 100 % | 0.75 W |
| **PPG sensor** | 3.3 V | 15 mA | 100 % | 0.05 W |
| **Accelerometer + Light sensor** | 3.3 V | 5 mA | 100 % | 0.02 W |
| **Gas‑mix blower (small DC pump)** | 12 V | 0.2 A | 20 % (cycling) | 0.48 W |
| **BLE radio** | 3.3 V | 20 mA (average) | 100 % | 0.07 W |
| **Safety isolation + regulators** | – | – | – | **≈ 0.3 W** (losses) |
| **Total (worst‑case)** | – | – | – | **≈ 6.5 W** |

> **Note:** This is a **conservative** estimate; actual average during a typical night (lights dimmed, Peltier off) is usually **2–3 W**.

### 3.2 Battery Sizing Formula  

```
Required Energy (Wh) = Avg Power (W) × Desired Runtime (h) / Efficiency
```

Assume:

* **Avg Power** = 3 W (lights on, electronics idle).  
* **Runtime** = 8 h (full night).  
* **Overall efficiency** = 0.85 (account for DC‑DC conversion, battery discharge curve).

```
Required Energy = 3 W × 8 h / 0.85 ≈ 28.2 Wh
```

A **3.7 V Li‑Ion 2 Ah** cell stores **7.4 Wh** ⇒ *insufficient*.  
You need roughly **4 × 2 Ah** cells in parallel (≈ 8 Ah) → **29.6 Wh**.

**Practical choice:** 4× **3000 mAh 18650s** in parallel (4S1P 12 V pack after step‑up) or a **single 12 V, 3 Ah Li‑Poly** pack (≈ 36 Wh). The latter is simpler for a portable bedside box.

### 3.3 Spreadsheet Template (Google‑Sheet)

| Component | Voltage (V) | Current (A) | Duty % | Power (W) | Hours per night | Energy (Wh) |
|-----------|-------------|------------|--------|-----------|----------------|--------------|
| LEDs | 12 | 0.17 | 100 | =12*0.17 | 8 | =12*0.17*8 |
| ESP32 | 3.3 | 0.25 | 100 | =3.3*0.25 | 8 | =3.3*0.25*8 |
| … | … | … | … | … | … | … |
| **Total** | – | – | – | =SUM(Power) | – | =SUM(Energy) |
| **Battery (Wh)** | – | – | – | – | – | **≥ Total** |

*Copy this layout into a Google‑Sheet and use conditional formatting to flag any row where **Energy > Battery**.*

### 3.4 Power‑Management Recommendations  

* **Step‑down buck (12 V → 5 V)** with **> 90 % efficiency** (e.g., **TPS62740**).  
* **DC‑DC boost (3.7 V → 12 V)** for the LED driver when running on a single‑cell Li‑Ion.  
* **Battery Management System (BMS)** with over‑voltage, under‑voltage, and **over‑current cut‑off** (500 mA).  
* **Two‑stage protection:** a **hardware fuse** (250 mA) + a **software watchdog** (shuts PWM if voltage < 3 V).  
* **Sleep mode** for the ESP32 during quiet phases (deep‑sleep → 10 µA).  

### 3.5 Deliverable  

* **Power‑Budget Spreadsheet** (shared link).  
* **Bill of Materials (including part numbers, cost, datasheet links).**  
* **Thermal analysis report** (e.g., LED junction temperature < 45 °C with 30 % duty).  

---

## 4️⃣ Integration – Closing the Loop (ML + Control)

### 4.1 High‑Level Control Flow  

```
[Sensor Fusion] --> [Stage & HRV Estimator] --> [Rest‑Score Predictor] 
       |                                 ^                               |
       |                                 |                               |
       |                                 |                               |
   (feedback) <-- [Adaptive Policy (RL/Rule‑Based)] <-- [Target Sleep Profile]
```

* **Target Sleep Profile** = User‑defined goal (e.g., “10 h total, ≥ 20 min REM, HRV HF > 0.8 s²).  
* **Adaptive Policy** – start with a **rule‑based engine** (if REM < 10 % && Time< 02:00 → increase blue‑light 5 % for 5 min). Once you accumulate 200+ nights of data, replace the rule set with a **model‑based RL** (e.g., **Proximal Policy Optimization**, PPO) that optimizes a reward function combining **objective metrics** (HRV, deep‑sleep minutes) and **subjective score** (self‑reported 1‑10).  

### 4.2 Safety‑First Policy Layer  

| Condition | Action | Why |
|-----------|--------|-----|
| **Light intensity > safety threshold** | Clamp PWM to max safe duty (e.g., 30 % for blue) | Prevent photic‑seizure risk. |
| **Gas sensor detects O₂ > 30 %** | Trigger **shutdown** of O₂‑enrichment valve + alarm | Fire hazard mitigation. |
| **EEG shows > 30 µV spike in the 20‑30 Hz band** (possible epileptiform) | **Abort** all light changes for the rest of the night; log event. | Clinical safety. |
| **Battery < 15 %** | Reduce LED duty to 10 % and display warning on UI | Avoid mid‑night power loss. |

All **safety conditions** execute on the **real‑time controller** (ESP32) – they cannot be overridden by the higher‑level ML policy.

### 4.3 User‑Interface (Phone App)

* **Dashboard** showing live HRV curve, EEG band power, gas‑mix levels.  
* **“Rest Score”** slider (1‑10) that the user fills out after waking.  
* **Profile editor** – set desired wake‑time, REM quota, temperature preference.  
* **Safety log** – any auto‑shutdown events are listed with timestamps for later review.  

The UI can be built with **Flutter** (cross‑platform) and communicates over **BLE** (custom GATT service). Example GATT layout:

| Service UUID | Characteristic | Data |
|--------------|----------------|------|
| `0x180D` (Heart Rate) | `0x2A37` | HRV metrics |
| `0x181A` (Environmental) | `0x2A6E` | CO₂, O₂ percentages |
| `0xFFE0` (Custom) | `0xFFE1` | EEG band‑power JSON |
| `0xFFE0` (Custom) | `0xFFE2` | Control commands (LED duty, pump speed) |
| `0xFFF0` (Safety) | `0xFFF1` | Fault flags |

---

## 5️⃣ Timeline – 0‑24 Months (Milestones)

| Month | Milestone | Owner |
|-------|-----------|-------|
| **0‑1** | Define requirement & risk‑analysis doc (ISO 14971). | Project Lead |
| **1‑2** | Run **chemical safety script** → final gas list + safety dossier. | Software Engineer |
| **2‑3** | Order **sensor hardware** (OpenBCI, MAX30102, MPU‑6050, LEDs). | Procurement |
| **3‑5** | Build **sensor‑fusion firmware**; bench‑test EEG + PWM noise. | Embedded Engineer |
| **5‑6** | Perform **power‑budget calculations**, order battery pack & regulators. | Electrical Engineer |
| **6‑8** | Assemble **first integrated prototype** (LED driver + sensors + MCU). | Integration Team |
| **8‑10** | Conduct **lab‑validation** against a commercial PSG (5 volunteers). | Research Assistant |
| **10‑12** | Build **offline ML pipeline** (feature extraction, training, export). | Data Scientist |
| **12‑14** | Implement **real‑time inference** on ESP32/phone; test closed‑loop operation. | Software Engineer |
| **14‑16** | Run **pilot human study** (N=10) – collect **objective + subjective** data, refine model. | Clinical Partner (IRB) |
| **16‑18** | Finalize **safety firmware** (clamps, watchdogs); full **IEC‑60601‑1 leak‑current test**. | Safety Engineer |
| **18‑20** | Prepare **regulatory Dossier** (FDA General Wellness, EU CE‑MDD). | Regulatory Lead |
| **20‑22** | Iterate hardware (optimize battery, improve enclosure). | Mechanical Engineer |
| **22‑24** | Draft **peer‑review article** + open‑source package (GitHub). | All Team Members |

> **Key point:** Each major milestone ends with a **tangible deliverable** (script, PCB, data set, safety report). This keeps progress measurable and helps you spot “stuck” phases early.

---

## 6️⃣ Cost Estimate (Prototype Phase)

| Item | Approx. Unit Cost | Qty | Total |
|------|-------------------|-----|-------|
| **OpenBCI Cyton** (incl. ADS1299 board) | $350 | 1 | $350 |
| **MAX30102 PPG module** | $10 | 2 | $20 |
| **MPU‑6050 / ICM‑20948** | $5 | 1 | $5 |
| **ESP32‑S3 dev board** | $8 | 1 | $8 |
| **LED strip (white+blue, 12 V, 2 W)** | $15 | 1 | $15 |
| **MOSFET driver (IRLZ44N)** | $1 | 3 | $3 |
| **Battery pack (12 V, 3 Ah Li‑Poly)** | $30 | 1 | $30 |
| **DC‑DC converters (buck + boost)** | $12 | 2 | $24 |
| **Gas sensors (electrochemical O₂, CO₂)** | $25 | 2 | $50 |
| **Blower / micro‑pump** | $12 | 1 | $12 |
| **Enclosure (3‑D printed + silicone gaskets)** | $40 | 1 | $40 |
| **Misc. (wires, connectors, PCBs, PCB fab)** | $30 | 1 | $30 |
| **Software licences / cloud compute (training)** | $0‑$200 | – | $200 |
| **Safety testing (leak‑current, IRB fees)** | $300 | – | $300 |
| **TOTAL** | – | – | **≈ $1,397** |

> **Note:** This is a **single‑unit development budget**. Mass production would drive component cost down dramatically (e.g., LED strips < $5, OpenBCI‑style EEG ASIC < $50 in volume).

---

## 7️⃣ Next‑Step Checklist (What to Do **today**)

1. **Clone the safety‑screen script** and run it against your candidate gases. Export the JSON and review the “hazard” flags.  
2. **Create a Google Sheet** using the energy‑budget template; plug in the exact LED specs you plan to buy. Verify you need at least a 12 V / 3 Ah pack.  
3. **Order a cheap OpenBCI‑Cyton kit** (or the **OpenBCI‑Cyton‑Synth** for a faster start) plus a MAX30102 breakout. These arrive in ~1 wk (US) – you’ll have the core sensors in hand.  
4. **Set up a small GitHub repo** (`sleepbox-dev`) with sub‑folders: `software/`, `hardware/`, `docs/`. Add a README that outlines the 24‑month milestones; this will keep the team aligned.  
5. **Schedule a 30‑min call** with a local **clinical sleep specialist** (or university sleep lab) to discuss IRB requirements for the pilot (5 volunteers). Early buy‑in smooths later compliance steps.  

---

## 8️⃣ Essential References (Free / Open‑Source)

| Topic | Reference | Link |
|-------|-----------|------|
| **Circadian Light & Melatonin** | CIE 205:2006 Action Spectrum for Melatonin Suppression | https://cie.co.at/standard/cie-205-2006 |
| **EEG for Sleep Staging** | “Sleep-EDF Database” (physionet) – open PSG recordings | https://physionet.org/content/sleep-edfx/1.0.0/ |
| **OpenBCI Documentation** | “Cyton Board User Guide” (v3.0) | https://docs.openbci.com/ |
| **HRV Analysis** | Task Force of the European Society (1996) – HRV standards | https://www.heartmath.com |
| **Light‑Induced Seizure Guidelines** | International League Against Epilepsy (ILAE) – Visual Stimuli Safety | https://www.ilae.org |
| **ISO 14971 Risk Management** | Free summary (ISO.org) | https://www.iso.org/standard/72737.html |
| **IEC‑60601‑1 Leakage Current** | IEC 60601‑1 Overview (PDF) | https://webstore.iec.ch |
| **RDKit Cheat‑Sheet** | “RDKit 2023 – Quickstart” | https://www.rdkit.org/docs/GettingStartedInPython.html |
| **TensorFlow Lite Micro** | “Deploying TinyML on ESP32” | https://www.tensorflow.org/lite/microcontrollers/esp32 |
| **Reinforcement Learning (PPO)** | OpenAI Spinning‑up tutorial | https://spinningup.openai.com |

---

## 9️⃣ Final Thought – From “Idea” to “Trustworthy Sleep‑Aid”

A **luxury sleep machine** must first **prove safety** before it can claim any performance benefit. The three practical steps above—*virtual chemical vetting, sensor‑validation, and a rigorous power budget*—give you **hard evidence** at every stage:

* **Safety** → a documented hazard‑analysis file and a proven‑safe gas mixture.  
* **Efficacy** → an EEG‑ + HRV‑based stage detector that matches clinical PSG to ≥ 80 % accuracy.  
* **Reliability** → power‑budget that guarantees 8 h operation with built‑in shutdowns if anything deviates.

Once those three foundations are in place, the **machine‑learning control loop** becomes a *value‑add* rather than a *risk*. The model simply learns to *minimize* the difference between the objective physiological targets it observes and the **subjective “I slept well” score** you ask the user to provide each morning. This concrete feedback loop is what turns a **conceptual “synthetic sedation”** into a **repeatable, user‑trusted product**.

Good luck building your first prototype—keep the safety dossier tidy, the data pipelines clean, and the user’s feeling of “enough rest” at the centre of every algorithmic decision. If you hit a roadblock, come back with the specific data set or code snippet; the community (and I) are happy to dive deeper. 🚀