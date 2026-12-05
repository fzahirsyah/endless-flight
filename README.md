# Endless Flight

A 3D flight game in a single HTML file, with an endless, procedurally generated world. It uses plain WebGL and Web Audio, with no libraries, build step or server.

## Play

Open `index.html` in a modern browser. You start parked on a runway.

## Features

- Endless terrain with seas, beaches, forests, deserts, mountains, cities and clouds
- Airports with lit runways, taxiways, terminals, control towers and hangars
- Five aircraft, each with its own handling, engine behaviour and sound
- Takeoff, landing, crashes, stalls, retractable gear and flaps
- Head-up display and round flight instruments
- Chase, cockpit and first-person cameras
- Metric and imperial units
- Day, sunset and night
- Touch controls for phones

## Controls

| Key | Action |
|---|---|
| W or ↑ | Nose down |
| S or ↓ | Nose up |
| A / D or ← / → | Roll left / right |
| Q / E | Rudder left / right |
| Shift | Throttle up |
| Z or Ctrl | Throttle down |
| G | Landing gear up / down |
| F / V | Flaps out / in |
| B | Wheel brakes |
| P | Change plane |
| C | Change camera |
| U | Change units |
| R (hold) | Level out |
| M | Sound on / off |

> **Warning:** in most browsers, Ctrl+W closes the tab. Use **Z** to reduce throttle.

Pitch can be inverted with the on-screen **Pitch** button. Sound starts after your first key press or tap.

### Phone

| Control | Action |
|---|---|
| Left stick | Pitch and roll |
| Right slider | Throttle |
| Middle buttons | Rudder, gear, flaps, brake |
| ☰ | Plane, camera, units and other settings |

## How to fly

### Takeoff

1. Hold **Shift** to add power.
2. Steer with **A / D** or **Q / E**. Propeller planes pull to the left.
3. At lift-off speed, shown on the HUD, hold **S** to raise the nose.
4. Press **G** to raise the gear.

### Landing

1. Follow the **RWY** guide on the HUD to the south end of a runway, then head north (000).
2. Reduce throttle, lower the gear (**G**) and extend flaps (**F**).
3. Descend gently with wings level, keeping some power and staying above stall speed.
4. After touchdown, cut the throttle and hold **B**.

## Aircraft

| Plane | Lift-off speed (no flaps) | Character |
|---|---|---|
| Turboprop | 189 km/h | Solid twin with a propeller drone |
| Fighter jet | 265 km/h | Fast, with an afterburner |
| Trainer | 121 km/h | Gentle piston single |
| Airliner | 284 km/h | Heavy, with slow engine response |
| Aerobatic biplane | 113 km/h | Light and quick, with a radial engine |

## Notes

The flight physics is a game-level approximation. Do not use it for real flight training.

## License

See [LICENSE](LICENSE).
