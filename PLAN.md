# Build plan: Indoor air quality and smart ventilation (Subject 9)

Two students, two branches, one merge. **Student A** builds the device. **Student B** builds the software and AI. Both work in parallel from the start because they share only the message format in section 3.

## 1. System

```
 DHT22 ──┐                     Wi-Fi / MQTT                    ┌── Dashboard (Streamlit)
 MQ-135 ─┤── ESP32 ──── telemetry ───► Mosquitto broker ───►───┤── CSV logger
         │     │  ◄──── commands  ◄──── (on a laptop)   ◄──────┘── CO2 forecast + occupancy
  RGB LED┘     │
  Servo ◄──────┘──── BLE ────► phone (nRF Connect)
```

The ESP32 applies the thresholds itself, so ventilation still works if Wi-Fi or the laptop is down.

## 2. Repository

```
air-quality-iot/
├── README.md          # how to run everything (written at merge)
├── CONTRACT.md        # section 3, changed only if both agree
├── firmware/          # A only (PlatformIO project + Wokwi files)
├── software/          # B only
│   ├── simulator.py   # fake ESP32
│   ├── logger.py
│   ├── dashboard.py
│   └── ai/
├── data/              # recorded CSV files (B)
└── docs/
    ├── hardware.md    # A: wiring, calibration, warm-up, drift
    └── software.md    # B: dashboard, models, results
```

A and B never edit the same folder, so the merge should have no conflicts.

## 3. Shared contract (agree on this first)

Topics, with `<id>` a random string such as `aq-7f3k`:

| Topic | Direction | Content |
|---|---|---|
| `<id>/telemetry` | ESP32 → PC, every 5 s | measurements |
| `<id>/status` | ESP32 → PC, retained | `online` / `offline` (MQTT last will) |
| `<id>/cmd` | PC → ESP32 | commands |

Telemetry:

```json
{"v":1,"seq":12,"uptime_s":360,"temp_c":23.4,"hum_pct":48.2,
 "co2_ppm":850,"raw_adc":1432,"level":"orange","window_deg":45,
 "mode":"auto","warming":false,"valid":true}
```

Commands:

```json
{"mode":"auto"}
{"mode":"manual","window_deg":90}
{"preopen":true,"duration_s":300}
```

| Level | CO2 (ppm) | LED | Window |
|---|---|---|---|
| good | below 800 | green | 0° |
| orange | 800 to 1200 | orange | 45° |
| bad | above 1200 | red, plus alert | 90° |

Use a 50 ppm margin before going back down a level, so the window does not oscillate. The PC adds the date and time when it receives a message.

## 4. Git workflow

Once, by one student: create a private GitHub repository, push the folder skeleton and `CONTRACT.md` to `main`, and invite the other.

| Who | Branch |
|---|---|
| A | `feature/device` |
| B | `feature/software` |

```bash
git clone <repo-url>
git switch -c feature/device      # B: feature/software
# work, then
git add firmware docs/hardware.md # B: software data docs/software.md
git commit -m "firmware: read DHT22 and MQ-135"
git push -u origin feature/device
```

- Commit after each task that works.
- Keep Wi-Fi and broker passwords in `firmware/include/secrets.h` and `software/.env`. Add both to `.gitignore` before the first commit.

## 5. Phase 0: setup (both together)

- [ ] Create the repository and both branches.
- [ ] Agree on section 3.
- [ ] A installs VS Code, PlatformIO and the Wokwi extension.
- [ ] B installs Python 3.11+, Mosquitto, `paho-mqtt`, `streamlit`, `pandas`, `scikit-learn`.
- [ ] Check which hardware you have (section 9).

## 6. Student A: device (`feature/device`)

| # | Task | Done when |
|---|---|---|
| A1 | Wokwi circuit: ESP32, DHT22, servo, RGB LED, potentiometer in place of the MQ-135 | All parts respond in simulation |
| A2 | Read sensors without `delay()`, median filter, reject out-of-range or missing values | A bad reading gives `valid:false` and does not move the window |
| A3 | Levels, hysteresis, LED, servo | Turning the potentiometer goes through all three levels |
| A4 | Wi-Fi and MQTT: publish, status, commands, automatic reconnection | Messages match the contract; manual mode moves the servo |
| A5 | Warm-up state: LED blue, `warming:true`, no automatic action | Visible at every start |
| A6 | BLE notification of a short string, such as `850;23.4;48;O` | Phone shows live values (**real hardware only**, Wokwi does not simulate Bluetooth) |
| A7 | Wire the real circuit | Same behaviour as in simulation |
| A8 | MQ-135 calibration and compensation, written in `docs/hardware.md` | Method, constants and drift measurements documented |

Libraries: PubSubClient, ArduinoJson, DHT sensor library, ESP32Servo, NimBLE-Arduino. In PubSubClient, call `setBufferSize(512)`, since the default is too small for the telemetry message.

In Wokwi, use the network `Wokwi-GUEST` (no password) and a public broker such as `broker.hivemq.com`. Anyone can read a public broker, so put nothing personal in messages or topic names.

### Wiring

| Part | ESP32 pin | Note |
|---|---|---|
| DHT22 data | GPIO 4 | 3.3 V, 10 kΩ pull-up if the sensor has no board |
| MQ-135 AOUT | GPIO 34 | through a divider, see below |
| Servo signal | GPIO 18 | power the servo from an external 5 V supply |
| RGB LED R, G, B | GPIO 25, 26, 27 | one 220 to 330 Ω resistor per colour |

Divider: `AOUT ── 10 kΩ ── GPIO34 ── 15 kΩ ── GND`, which turns 5 V into 3.0 V. The MQ-135 is powered from 5 V. Connect all grounds together.

### Calibration

1. Power a new sensor for at least 24 h before trusting it.
2. At each start, wait about 5 minutes (adjust after observing when the reading settles).
3. Compute the sensor resistance: `Rs = RL × (5 − Vout) / Vout`, where `Vout = Vadc × 25/15` and `RL` is the load resistor measured on your module.
4. Outdoors, record `R0` as the reference for about 420 ppm.
5. Estimate `ppm = a × (Rs/R0)^b`. Community values `a = 116.6`, `b = −2.769` are a starting point, not a guarantee.
6. Fit a temperature and humidity correction from your own recordings, and compare with a reference CO2 meter if you can borrow one.

Without an NDIR sensor, call the value **estimated CO2** in the report: the MQ-135 also reacts to other gases.

## 7. Student B: software and AI (`feature/software`)

| # | Task | Done when |
|---|---|---|
| B1 | Local Mosquitto with a username and password | Publish and subscribe work from another device on the network |
| B2 | `simulator.py`: fake telemetry with rising CO2 (people present), falling CO2 (window open), and faulty values | Follows the contract and reacts to commands |
| B3 | `logger.py`: validate each message, add date and time, save to CSV | Invalid messages are rejected and counted |
| B4 | Dashboard: live values, level colour, curves, online/offline, manual control | Works entirely with the simulator |
| B5 | CO2 forecast 10 minutes ahead | Beats the "same as now" baseline on unseen data (MAE) |
| B6 | Send `preopen` when the forecast will cross 1200 ppm | Window opens before the threshold in a simulated run |
| B7 | Occupancy estimate (empty, few, many) from the slope and shape of the curve | Accuracy measured against noted headcounts |
| B8 | Correlation with class timetable (extension) | Chart of CO2 by time slot in the dashboard |

For B5, start with a linear regression on the last 10 minutes of values and their slope. Split train and test by time, never randomly. Develop on simulated data, then **retrain and report results on real data**.

Mosquitto 2 accepts only local connections by default: add a `listener 1883` line and a password file, and allow port 1883 in the Windows firewall.

## 8. Merge, tests and deployment

### Merge (both together)

1. Each opens a pull request to `main`; the other reads it and runs it.
2. Merge `feature/device`, then `feature/software`.
3. Do all later fixes in short branches from `main`.
4. Tag the version you demonstrate: `git tag v1.0` then `git push --tags`.

### Integration tests

| # | Test | Expected |
|---|---|---|
| T1 | Wokwi with the dashboard, both on the same public broker | Values appear and commands work |
| T2 | Real ESP32 with local Mosquitto | Same, with a delay under 2 s |
| T3 | Breathe near the sensor | Level rises, window opens, alert shows |
| T4 | Unplug the DHT22 | `valid:false`, no erratic movement |
| T5 | Stop the broker | ESP32 keeps controlling the window, then reconnects |
| T6 | Cut the ESP32 power | Dashboard shows offline |
| T7 | Phone over BLE while Wi-Fi is running | Both work together |
| T8 | Run for 2 hours | No reboot, no frozen values |

### Deployment in a room

- [ ] Place the sensor at table height, away from windows, doors and people's breath.
- [ ] Put the ESP32 and wiring in a box with openings for air.
- [ ] Run the broker, logger and dashboard on one laptop on the same Wi-Fi (2.4 GHz). School networks often block device-to-device traffic, so plan a phone hotspot.
- [ ] Record several class sessions, noting headcount and window opening times. This is the data for B5 and B7.
- [ ] Recheck the calibration, retrain the model, rehearse the demo.
- [ ] Keep a video of a working run in case the demo fails.

## 9. Hardware list

ESP32 DevKit, MQ-135 module (or NDIR sensor such as MH-Z19 or SCD40, which needs different code), DHT22, SG90 servo, RGB LED, resistors (3 × 220 Ω, 10 kΩ, 15 kΩ), breadboard, jumper wires, USB cable, external 5 V supply.

## 10. Order of work

| Step | A | B | Checkpoint |
|---|---|---|---|
| 1 | Phase 0 | Phase 0 | Contract agreed |
| 2 | A1 to A3 | B1 to B3 | Each side runs alone |
| 3 | A4, A5 | B4, B5 | Early test T1, without merging (run both branches) |
| 4 | A6 to A8 | B6 to B8 | Real sensor data recorded |
| 5 | Merge, T1 to T8 | Merge, T1 to T8 | `v1.0` |
| 6 | Deployment, report | Deployment, report | Demo |

Start the MQ-135 burn-in and the data recording as early as the hardware allows: they take real time and cannot be rushed.

**Extension for A, if time remains:** add a second air sensor on GPIO 35 and compare the two curves.

**Before the oral exam:** explain your part to each other. The examiner may ask either of you about any part.
