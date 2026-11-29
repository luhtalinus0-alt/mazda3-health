# Mazda3 Health

A one-file web page (`index.html`) that reads a 2015 Mazda3 (SkyActiv-G petrol) through a Bluetooth LE OBD-II reader
and warns about problems early. It runs in Chrome on Android, or Chrome on a laptop.

It only **reads** from the car. It never clears codes or changes anything in the car.

## What it watches
- **Fault codes:** stored, pending (early warnings the car has seen once, before the check-engine light comes on)
  and permanent. Each one comes with a plain-English description and advice.
- **Check-engine light** and **emissions readiness** (useful before an inspection).
- **Battery:** resting voltage (connect *before* starting the car to get this), the dip while starting, and charging
  voltage while driving. The i-stop system is hard on batteries, so this is the most useful early warning.
- **Coolant temperature:** overheating, a thermostat stuck open, slow warm-up.
- **Fuel trims:** the engine correcting for too much air or fuel. Drifting trims point to air leaks, a dirty MAF
  sensor or fuel delivery problems, often before a code appears.
- **Warm idle speed.**
- **Trends over trips** (Trends tab): resting battery, starting voltage, fuel trim, warm-up time and hottest coolant,
  saved per trip on the phone.

## Checking a car to buy
Pick **Checking a car to buy** in the "Using it for" menu at the top. Works on most petrol cars from 2006 and
diesels from 2007, not just Mazdas. The **Buyer report** tab gives:
- **A verdict** (red flags / things to ask about / no problems found) from the reader's findings: check-engine light,
  stored, pending and permanent codes, **codes cleared recently** (km, warm-ups and time since clearing, plus
  unfinished self-tests), engine already warm when you arrived, battery and alternator, idle smoothness, fuel
  mixture, cooling, the **VIN**, and the engine computer's odometer where the car reports it (compared with the dash).
- **Expected maintenance after buying**, from the year, km, fuel, gearbox, timing belt/chain and whether there are
  service receipts, with rough Australian prices and a "budget now" total added to the asking price.
- **A check-by-eye list** for what the reader can't see (PPSR, warning-light bulbs, smoke, oil cap, rust, flood
  damage, test-drive feel).
- **Saved checks** to compare cars. Cars you check are never added to your Mazda's trip history.

**Demo used car** shows a car with recently cleared codes, a warm engine, a tired battery and a rough idle.

## What it can't see
Standard OBD-II covers the engine and emissions. Brakes, ABS, airbags, suspension, tyres and most transmission data
use Mazda's own codes, which this page doesn't read. It also can't see oil level, belts or hoses.

## Using it
1. Buy a **Bluetooth LE** reader (OBDLink CX, or Vgate iCar Pro BLE). Avoid cheap "ELM327 v1.5" clones.
2. Open the page in **Chrome** from its **https://** address (Chrome only allows Bluetooth on https pages).
3. Plug the reader into the port under the dashboard (driver's side, above the pedals).
4. Tap **Connect reader**, pick the reader in the list, then start the car.
5. Keep the screen on while driving; the page stops reading if the phone locks or Chrome goes to the background.

Try **Demo car** first: it simulates a Mazda3 with a slightly weak battery and an early lean-mixture warning (P0171).

## Your data
Trips are stored only in this browser on this device (`localStorage`). **Export data** downloads them as JSON;
**Clear history** deletes them.

## Normal ranges shown on each reading
Every reading on the page shows the normal range for this car and a plain-English verdict:
**✓ Normal**, **ℹ normal for right now** (for example while warming up), **⚠ keep an eye on it** or **⚠ get it checked**.

| Reading | Normal |
|---|---|
| Battery, car off | 12.4–12.8 V |
| Battery, ignition on | 12.0–12.6 V |
| Battery, engine running | 13.2–14.8 V (short dips to about 12.5 V are Mazda's smart charging) |
| Voltage while starting | stays above 10 V |
| Coolant | 85–100 °C once warm; warm-up 5–12 minutes from cold |
| Engine oil (if reported) | 90–115 °C once warm |
| Fuel trims (warm engine) | −5 to +5 % |
| Warm idle | 650–750 rpm |
| Air flow (MAF), warm idle | about 2–4 g/s |
| Intake pressure, warm idle | 25–40 kPa |
| Ignition timing, idle | about 5–20° |

## Thresholds used for warnings
| Check | Caution | Warning |
|---|---|---|
| Resting battery (ignition off) | below 12.4 V | below 12.2 V |
| Voltage while starting | | below 9.6 V |
| Charging voltage (engine running) | | below 12.3 V for 90 s, or above 15.3 V for 30 s |
| Coolant | 104 °C for 30 s | 110 °C for 15 s |
| Long-term fuel trim (warm engine) | ±10 % for 60 s | ±15 % (or total trim ±22 %) for 60 s |
| Warm idle | above 1100 rpm for 60 s | |

These are general rules of thumb, not Mazda service limits. A warning means "get it checked", not a diagnosis.
