# Rod-pump well monitoring at the edge

Sample applications and configuration files for the Barbara Academy tutorial
**Edge analytics for rod-pump wells**. The tutorial deploys a complete
monitoring stack for a simulated oil well with a sucker-rod (beam) pump on a
Barbara Edge Node: data acquisition over Modbus TCP, fault detection at the
edge, storage in InfluxDB and a Grafana dashboard with the dynamometer card.

Follow the tutorial at <https://academy.barbara.tech/guides/oil-and-gas/rod-pump-well-monitoring/overview/>.

## Contents

| Folder | What it is |
|---|---|
| `rod-pump-simulator/` | Docker application that simulates the well. It serves 13 process variables over **Modbus TCP** (port `5020`) and publishes the **dynamometer card** of every stroke over MQTT. The active fault is set in its App Config. |
| `rod-pump-detector/` | Docker application that diagnoses the well. It subscribes to the telemetry that the Modbus Connector publishes, applies rules and an EWMA z-score, and publishes the well `status` and `alarm`. |
| `app-configs/` | App Configs for the Marketplace applications: **Modbus Connector**, **MQTT-Influxdb Ingester**, **Ping** and **Grafana** (with the preloaded dashboard). `grafana-dashboard-pad01.json` is the same dashboard, to import it manually. |

The ZIP archives to upload to the Barbara App Library are attached to each
[release](https://github.com/Barbaraedge/academy_rod_pump_monitoring_tutorial/releases).
To build them yourself, compress the content of each application folder
(`docker-compose.yml` and `imageSource/`), not the folder itself.

## Data flow

| MQTT topic | Publisher | Rate |
|---|---|---|
| `acme/pad01/well01/rodpump/telemetry` | Modbus Connector | every 2 s |
| `acme/pad01/well01/rodpump/dynocard` | Rod Pump Simulator | one card per stroke (6.7 s at 9 strokes/min) |
| `acme/pad01/well01/rodpump/status` | Rod Pump Detector | with every telemetry message |
| `acme/pad01/well01/rodpump/alarm` | Rod Pump Detector | on state changes only (QoS 1) |

All messages follow the Barbara Standard Data Model. The status payload is
`{state, code, score, cause}`, with these codes:

| Code | State |
|---|---|
| 0 | `normal` |
| 1 | `anomaly` (statistical) |
| 2 | `pump_wear` |
| 3 | `fluid_pound` |
| 4 | `gas_lock` |
| 5 | `rod_break` |
| 6 | `no_communication` |

## Modbus register map

Holding registers, IEEE 754 float32, big-endian (high word first),
zero-based addresses, slave ID 1.

| Address | Variable | Unit |
|---|---|---|
| 0 | `strokes_per_min` | strokes/min |
| 2 | `max_load` | kN |
| 4 | `min_load` | kN |
| 6 | `pump_fill_pct` | % |
| 8 | `motor_current` | A |
| 10 | `gearbox_torque` | kN·m |
| 12 | `vfd_frequency` | Hz |
| 14 | `tubing_pressure` | bar |
| 16 | `casing_pressure` | bar |
| 18 | `wellhead_temp` | °C |
| 20 | `gross_flow` | m³/d |
| 22 | `water_cut_pct` | % |
| 24 | `power_kw` | kW |

## Simulated faults

Set `fault` in the App Config of the Rod Pump Simulator. The application
reloads its configuration in about one second, without a restart.

| `fault` | Effect |
|---|---|
| `normal` | Healthy well, pump fill around 95%. |
| `fluid_pound` | Incomplete pump fillage (60%): the load drops late in the downstroke. |
| `gas_lock` | Gas in the pump: very low fill and almost no flow. |
| `pump_wear` | Progressive leakage: flow drops while the fill stays normal. Reaches its maximum after `wearMinutes`. |
| `rod_break` | The rod string parts: the load collapses and the flow stops. |
| `comms_loss` | The Modbus server stops, as if the field device were unreachable. |

## Run locally

Each application folder has a `docker-compose_dev.yml` that mounts
`appconfigDev/` and reads `barbarasecrets.env`, so you can run it on your
computer next to a local MQTT broker:

```bash
cd rod-pump-simulator
docker compose -f docker-compose_dev.yml up --build
```

## Disclaimer

The simulated values are plausible for a demo and do not come from a real well.

## License

This sample is released under the [Apache License 2.0](LICENSE).
