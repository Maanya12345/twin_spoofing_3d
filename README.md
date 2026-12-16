# Digital Twin Residual-Based GPS Spoofing Detection for Delivery Drones

**India Space Lab | Advanced Drone Technology Project | Ref. ISL/IND/75/2026 | Topic 4(b)**
Project period: 02 Nov to 16 Dec 2026

Student name: ____________  Institute: ____________  Roll no.: ____________  Enrollment no.: ____________

## 1. What this project does

Drones navigate by GPS, and GPS signals can be faked ("spoofing"). A spoofed drone is led away
without knowing it. This project builds a **digital twin** that tracks the drone's position from
its speed sensors (IMU and optical flow), which a radio attacker cannot fake. The twin listens to
GPS only very slowly. The distance between GPS and twin is the **residual**.

- Residual above **8 m for 0.5 s** means a spoofing attack is declared.
- GPS is then ignored, the delivery is abandoned, and the drone **flies home on the twin** and lands.

Real-life use: delivery, inspection and emergency drones in cities, where GPS interference has been reported.

## 2. Folder contents

| Path | What it is |
|---|---|
| `index.html` | Start page linking to everything (open this first) |
| `demos/twin_spoofing_google_maps.html` | **Main demo.** Two real Google Maps: real location vs GPS-reported location |
| `demos/twin_spoofing_3d.html` | 3D city simulation with live latitude/longitude and operator alert log |
| `demos/twin_spoofing_demo.html` | Simple guided 2D version for explaining the idea |
| `report/ISL_Project_Report_Digital_Twin_GPS_Spoofing.docx` | Full 43-page project report (editable) |
| `report/ISL_Project_Report_Digital_Twin_GPS_Spoofing.pdf` | Same report as PDF |
| `simulation/simulation_experiments.py` | Python simulator that produced every number and figure in the report |

## 3. How to run the demos

Open `index.html` in Chrome (internet needed for maps and the 3D library). In any demo press the
buttons in order:

1. **Normal flight**: no attack, shows there is no false alarm.
2. **Attack, no defence**: at 15 s the hacker starts fake GPS; the drone is dragged out of its area.
3. **Attack, with twin defence**: same attack; the alarm fires, GPS is ignored, the drone returns home.

Use the attack selector for a 2 m/s drift, a very slow 0.25 m/s drift, or a sudden 40 m jump.
The scorecard fills in so all three scenarios can be compared.

### Google Maps demo

- **No key:** works with Google's keyless embed; each map shows a pin refreshed about every 2 s.
  Google may change or block this embed at any time.
- **With a key (recommended):** create a free key in Google Cloud Console, enable
  **Maps JavaScript API**, paste it into the box and press *Load Google Maps JS API*. You get moving
  markers, route, trails and geofence on both maps. If the key is restricted by website, remove the
  restriction for the demo or serve the folder locally:
  `python3 -m http.server` then open `http://localhost:8000`.
- **Use my real GPS location** moves the mission start to your current location (browser permission needed).
- The default start is near the India Space Lab address in Janakpuri, New Delhi. Coordinates are approximate.

## 4. Regenerating the report results

```bash
pip install numpy matplotlib
python3 simulation/simulation_experiments.py
```
This reruns all experiments (about 60 flights per condition) and rewrites the figures and `results.json`.
Random seeds are fixed, so results are reproducible.

## 5. Key results (simulation)

| Metric | Result |
|---|---|
| False alarms, 60 normal flights | 0% |
| Detection delay, 1 / 2 / 4 m/s drift | 10.3 s / 5.2 s / 2.8 s (mean) |
| Sudden jump of 25 m or more | detected in about 0.45 s |
| Landing error with defence, 2 m/s drift | 3.8 m mean, 9.0 m worst |
| Landing error without defence, 2 m/s drift | about 118 m, outside the geofence |

## 6. Limitations (stated honestly)

- Very slow attacks (0.25 m/s) were detected in only about half of the flights.
- Twin error grows with time without GPS, so long return legs are less accurate.
- If an attacker also blinds the optical-flow sensor, the twin loses its advantage.
- Point-mass 2D model with Gaussian noise; no real flight test was done. All numbers are simulation results.

## 7. Safety and ethics

This project is defensive only. The attack is modelled as a position offset; no spoofing transmitter
or radio method is described. Transmitting counterfeit navigation signals is illegal. Real flight
tests must follow India's Drone Rules, 2021 and Digital Sky procedures.

## 8. Next steps

Replay real PX4/ArduPilot flight logs, add an adaptive detector (CUSUM), add barometer and visual
odometry to the twin, extend to a multi-drone swarm, and run hardware-in-the-loop tests.
