![Gudrus Namas — Smart Home & Energy Intelligence](assets/cover.png)

# Gudrus Namas

**A self-hosted smart home and heating intelligence platform built for a real residential environment.**

Gudrus Namas is my personal engineering project, combining industrial communication, IoT, software development and time-series analytics. Its first major application is pellet-heating monitoring: turning raw equipment telemetry into useful information about system performance, fuel consumption, maintenance and reliability.

**Built by Vilius Šerpetauskas · Raspberry Pi 5 · Home Assistant · AI-assisted engineering**

## Inside the app

English adaptations of my Home Assistant screenshots. Select an image to view it at full size.

[![Heating overview with room temperature, boiler telemetry and pellet costs](assets/heating.webp)](assets/heating.webp)

| Room thermostat | Pellet inventory | Ash bin maintenance |
| :---: | :---: | :---: |
| [![Thermostat modes and setpoint](assets/thermostat.webp)](assets/thermostat.webp) | [![Pellet balance and refill entry](assets/pellets.webp)](assets/pellets.webp) | [![Ash level and maintenance estimate](assets/ash-bin.webp)](assets/ash-bin.webp) |

## What the platform does

| Capability | Implementation |
|---|---|
| Heating monitoring | Boiler and burner telemetry, operating modes, temperatures and heating cycles |
| Fuel & energy analytics | Calculated pellet consumption, fuel costs, estimated hopper balance and circulation-pump analysis |
| Maintenance tracking | Cleaning history, maintenance events and estimated ash accumulation |
| Smart thermostat integration | Local MQTT connectivity, thermostat demand analysis and configurable access |
| Data visualization | Custom mobile-oriented Home Assistant dashboards, historical charts and Grafana |
| Diagnostics & resilience | Data freshness checks, alert history, service monitoring, backups and recovery workflows |
| AI-assisted analysis | Structured telemetry exports designed to support engineering interpretation and troubleshooting |

## System architecture

![High-level conceptual architecture, from equipment telemetry to local processing, storage, dashboards and AI-assisted analysis](assets/architecture.png)

The system runs on a compact Linux server using Docker Compose. Heating data is acquired through an RS485 integration and connected thermostat data through MQTT. Home Assistant and Python components normalize telemetry and calculate derived indicators, while SQLite and InfluxDB support different categories of historical records. Home Assistant and Grafana present the results.

The diagram describes functional layers, not a network or security configuration. It intentionally excludes deployment addresses, accounts, credentials and physical installation details.

## Engineering approach

- **Local-first:** collect, process and display sensor data on self-hosted infrastructure.
- **Trustworthy telemetry:** distinguish measured, calculated, estimated and unavailable values.
- **Data completeness:** missing samples are not treated as zeros; interrupted cycles are marked incomplete instead of extrapolated.
- **Traceable calculations:** retain historical records and manual maintenance or fuel events; export data for review.
- **Maintainability:** use versioned releases, regression tests, configuration validation and documented rollback procedures.
- **Privacy by design:** keep operational configurations and household data private; use controlled access and encrypted backups.

## Technology stack

| Layer | Technologies |
|---|---|
| Compute & platform | Raspberry Pi 5, Debian Linux, SSD, Docker, Docker Compose |
| Automation & integration | Home Assistant, MQTT / Mosquitto, Node-RED, ESPHome, RS485 |
| Application development | Python, JavaScript, YAML |
| Data & analytics | SQLite, InfluxDB, Grafana, CSV exports |
| Operations & reliability | Git, GitHub, Restic, Tailscale, Uptime Kuma, system monitoring |

## Applied AI

AI is used as an engineering assistant for development, diagnostics and the interpretation of structured telemetry. The project includes an AI Analyst export workflow that packages heating cycles, thermostat demand, temperature behavior and data-quality context into a format suitable for further analysis.

The goal is to support evidence-based engineering decisions and explore predictive heating strategies. **AI-assisted analysis is not the same as autonomous safety-critical control.** The boiler controller retains its own protective logic.

## Project status

**Active personal project · Heating module V3.7.6.1 · December 2026**

| Status | Scope |
|---|---|
| Established foundation | Self-hosted infrastructure, heating acquisition, custom dashboards, storage, analytics and backup workflows |
| Under active refinement | Cycle completeness, thermostat demand analysis, maintenance tracking, sensor calibration and mobile UI |
| Next steps | Improve pump measurement coverage, validate temperature measurements, refine weather-based thermal modeling and predictive analytics |

V3.7.6.1 is the latest versioned heating module identified in the project repository during this review. Deployment and full restore verification for this specific version are separate checks; the version label is not a claim that every feature has been validated on the live system.

## About the project

Gudrus Namas demonstrates how industrial engineering principles can be applied to consumer IoT: hardware integration, data acquisition, transparent analytics, maintainable software and reliable operations.

**Author:** Vilius Šerpetauskas — Production Engineer | Automation, IoT & AI-assisted Engineering

[LinkedIn](https://www.linkedin.com/in/vilius-%C5%A1erpetauskas-74266a225/)

---

*This is a public-facing project overview, not an installation guide or an open-source distribution of the operational system.*
