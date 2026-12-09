# Multi-Zone Supervisory Optimum Start/Stop over Evohome and RAMSES-II
**A classic BMS supervisory function built on a home heating system: for each of ~18 zones, learn how fast the room heats and cools, then start heating just early enough to reach setpoint at the occupied time (optimum start) and set back just early enough to coast to the end of occupancy (optimum stop). Home Assistant / Node-RED is the supervisor; the two Honeywell Evohome systems execute, commanded locally over RAMSES-II radio. Results are measured against an on/off baseline before the OpenTherm stage builds on it.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-supervisory%20control-blue)
![Status](https://img.shields.io/badge/Status-Design%20stage-yellow)

> **The short version:**
> - **When to heat** is decided per zone by learned **heat-up and cool-down rates** (°C/h, as a function of outdoor temperature), not by fixed schedule offsets.
> - **The supervisor** (Node-RED, on the [supervisory layer](https://github.com/the-control-cabinet/ha-node-red-supervisory-layer)) holds the occupancy schedule and sends **temporary zone setpoints** to Evohome over **RAMSES-II**: local, no cloud, through the already-audited transmit path.
> - **Evohome keeps** room control, its HR92s and the UFH. Its own optimisation is switched off so the two don't fight.
> - **Measured** against the plant-monitoring baseline: arrival accuracy (minutes early/late), heating hours, gas per degree-day.
> - **Then the OpenTherm stage builds on it:** a flow-temperature **boost** during preheat shortens heat-up, and the rates are re-learned.
>
> **Where it stands (9 Dec 2026):** design stage: per-zone learned rates and shadow-mode commissioning designed; December data added group underfloor starts (no single-zone mornings), a ~1 h dead time for screed zones and neighbour coupling.

**Delivery sequence:** A plant-monitoring baseline → B supervisory layer → **C optimum start/stop (this repo)** → E OpenTherm on the boiler (D, the PID rig exercise, runs in parallel). See the [portfolio hub](https://github.com/the-control-cabinet).

**Portfolio position:** Management/automation level · supervisory control. **Runs on:** [HA + Node-RED supervisory layer](https://github.com/the-control-cabinet/ha-node-red-supervisory-layer) (platform, command authority, fail-safe patterns). Related: [Evohome & RAMSES-II](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration) · [Heating plant monitoring](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome) · [OpenTherm control](https://github.com/the-control-cabinet/opentherm-boiler-control-esphome) · [BLE presence](https://github.com/the-control-cabinet/esp32-ble-presence-network) · [Energy dashboard](https://github.com/the-control-cabinet/home-energy-dashboard)

---

## What the data already shows (Nov-Dec 2026)

Before building anything, the plant monitoring and RAMSES-II data answered some of the design questions:

| Finding | Evidence | Effect on this design |
|---|---|---|
| Evohome's **advanced load scaling held the underfloor relay at ~49 % duty** while zones asked ~78 %; switched off, the relay ran 195 min instead of 96 and the rooms finished warmer | [Evohome B9](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B9-ufh-and-radiator-behaviour.md#addendum-17-18-nov-2026-als-off-and-the-hcc80r-bindings) | Leave load scaling off; learned heat-up rates must come from data taken with it off |
| The **Dining** room plateaus ~0.5 °C short on weekday mornings while the underfloor relay runs 4-5 min in 20 | [Evohome B9](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B9-ufh-and-radiator-behaviour.md#addendum-23-26-nov-2026-the-dining-morning-plateau-the-play-room-and-48-second-ufh-pulses) | A start-time model alone won't fix it: the supervisor also needs to decide the underfloor relay's duty |
| The zone-to-relay curve is Evohome's own, steep, and follows the highest zone | [Evohome B8 §8](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B8-ufh-demand-decoding.md) | Read zone demands directly as the model's input |
| Per-zone heat demand is available from long-term statistics (12-29 Nov: Dining and Family lead downstairs) | [Evohome B12](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B12-hub-settings-and-change-log.md#zone-heat-demand-12-29-nov-2026-from-long-term-statistics) | Training data for heat-up and cool-down rates already exists |
| **Evohome's optimum start brings Dining on alone at ~04:35 every morning**, 54-153 min before any other underfloor zone; the manifold overshoots (>60 °C) only on single-zone flow (12 % of one-zone pumping time, 0 % with two or more) | [Plant doc 10](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/10-understairs-ufh-and-circuits.md), [Evohome B9](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B9-ufh-and-radiator-behaviour.md) | **Group underfloor starts:** never start one UFH zone alone (start a partner zone with it, or bring the slowest zones forward together) until a manifold bypass is fitted |
| **The Hall's heat-up rate measured on a one-zone day:** +0.44 K per hour of real heating after a ~1 h lag; it then held 21.2 °C for over an hour with no heat (screed storage), and held ~19.5 °C all the next day on gains from neighbouring rooms | [Plant doc 10](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/10-understairs-ufh-and-circuits.md), [Evohome B9](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B9-ufh-and-radiator-behaviour.md) | Model a dead time (~1 h) plus a rate for screed zones; model coupling to neighbouring rooms; stop early (optimum stop) on screed zones |
| **The hub under-delivers near setpoint:** Hall at ~70 % demand got ~15 % heating time and stalled 0.8 K short for 4 h | [Evohome B9](https://github.com/the-control-cabinet/evohome-heating-controls-ramses-integration/blob/main/docs/B9-ufh-and-radiator-behaviour.md) | Arrival accuracy must be judged on delivered heat, not on Evohome's demand; the supervisor may need to raise the target to get the delivery |

## Where it sits: the control hierarchy

| Layer | Decides | Delivered by |
|---|---|---|
| **Supervisory** | **When** each zone heats | **This repo**, on the [supervisory layer](https://github.com/the-control-cabinet/ha-node-red-supervisory-layer) (Node-RED → RAMSES-II) |
| Zone control | Whether each room needs heat now | Evohome (unchanged) |
| Plant control | How hard the boiler works | On/off today → [OpenTherm + PID](https://github.com/the-control-cabinet/opentherm-boiler-control-esphome) later |
| Measurement | What happened | [Plant monitoring](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome), RAMSES, [energy dashboard](https://github.com/the-control-cabinet/home-energy-dashboard) |

```mermaid
flowchart LR
    OCC["Occupancy schedule (HA)<br/>+ optional BLE presence"] --> SUP["Supervisor<br/>(HA / Node-RED)"]
    MOD["Learned rates per zone<br/>heat-up / cool-down vs outdoor"] --> SUP
    OUT["Outdoor temp"] --> SUP
    RT["Zone temps (RAMSES)"] --> SUP
    SUP -->|"temporary setpoints<br/>RAMSES-II (audited transmit)"| EVO["Evohome zones"]
    EVO --> BOIL["Boiler (on/off now, OpenTherm later)"]
    RT -.->|"learning"| MOD
```

## Documents

| Doc | Contents |
|---|---|
| [01 Scope and design](docs/01-scope-and-design.md) | Functions, inputs and outputs, Evohome settings, command path |
| [02 Learning model](docs/02-learning-model.md) | Rate estimation, data quality, per-zone parameters |
| [03 Algorithms](docs/03-algorithms.md) | Optimum start, optimum stop, limits, fall-backs |
| [04 Commissioning and measurement](docs/04-commissioning-and-measurement.md) | Tests, metrics, the baseline comparison |
| [05 Building on it with OpenTherm](docs/05-opentherm-integration.md) | Preheat boost, re-learning, interactions |

## Roadmap
- [ ] Prerequisite: the [supervisory layer](https://github.com/the-control-cabinet/ha-node-red-supervisory-layer) in place (Node-RED, command authority, heartbeat, proof flow)
- [ ] Baseline: per-zone heat-up and cool-down data from the plant-monitoring period (step A)
- [ ] Learning model running in "shadow mode": predicting start times, not acting
- [ ] Live on 2-3 zones (one UFH, two radiator), then all zones
- [ ] Measurement report vs the baseline
- [ ] Re-learn after OpenTherm; add the preheat boost (with the OpenTherm repo)

## Skills demonstrated (as built)
| Skill | Evidence |
|---|---|
| Supervisory control | Optimum start/stop across ~18 zones |
| Adaptive modelling | Learned heat-up/cool-down rates vs outdoor temperature |
| Integration | HA/Node-RED supervisor over RAMSES-II to two Evohome systems |
| Measurement and verification | Arrival accuracy and energy vs a baseline |
| Safe command authority | Audited transmit tier; shadow mode before acting |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet). MIT Licence.*
