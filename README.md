![Gudrus Namas — Smart Home & Energy Intelligence](assets/cover.png)

# Gudrus Namas

**A self-hosted smart home and heating intelligence platform built for a real residential environment.**

Gudrus Namas is my personal engineering project, combining industrial communication, IoT, software development and time-series analytics. It began with pellet-heating monitoring and now brings heating, water-heater electricity accounting and household energy visualization together in one local interface.

**Built by Vilius Šerpetauskas · Raspberry Pi 5 · Home Assistant · AI-assisted engineering**

## Inside the app · V3.8.8

Browser captures of the actual versioned dashboard components running with a synthetic demonstration dataset. Some labels are adapted into English for the portfolio. No live household readings or private deployment information are shown. Select any image to view it at full size.

[View the complete dashboard gallery](GALLERY.md)

### Heating overview

[![Heating dashboard with room temperature history and two-hour forecast, animated boiler and radiator circuit, pellet and ash levels, and weekly fuel consumption](assets/heating.webp)](assets/heating.webp)

### Mobile controls

| Thermostat | Pellet inventory | Ash-bin maintenance |
| :---: | :---: | :---: |
| [![Thermostat control modal](assets/thermostat.webp)](assets/thermostat.webp) | [![Pellet inventory and refill modal](assets/pellets.webp)](assets/pellets.webp) | [![Ash level and emptying modal](assets/ash-bin.webp)](assets/ash-bin.webp) |

### Weather-responsive design

Weather changes the appearance of the same interface. Rain droplets and frost remain behind readable telemetry, while animated combustion, water flow and radiator heating reflect the equipment states. Each user can choose an animation mode. A clear night can show occasional shooting stars.

| Rain on glass · mobile | Clear night · mobile |
| :---: | :---: |
| [![Rain droplets behind heating telemetry](assets/mobile-rain.webp)](assets/mobile-rain.webp) | [![Night sky with a shooting star and active heating](assets/night.webp)](assets/night.webp) |

[![Snowfall and subtle frost on the heating dashboard](assets/snow.webp)](assets/snow.webp)

### Electricity

[![Water heater electricity accounting with consumption, costs and household energy charts](assets/electricity.webp)](assets/electricity.webp)

The electricity module supports period totals, optional day/night tariffs, meter-based history and data coverage indicators. The captured values and home-meter charts illustrate the interface; they are not evidence of live meter installation.

## What the platform does

| Capability | Implementation |
|---|---|
| Heating monitoring | Boiler and burner telemetry, operating modes, temperatures, heating cycles and animated circuit visualization |
| Fuel & energy analytics | Controller-reported pellet level, calculated consumption, costs and forecasts; pump and water-heater electricity accounting |
| Maintenance tracking | Cleaning history, maintenance events, adjustable reminders and estimated ash accumulation |
| Smart thermostat integration | Local MQTT connectivity, thermostat demand analysis and configurable access |
| Data visualization | Responsive Home Assistant dashboard, modal controls, consumption charts, weather panorama and Grafana |
| Predictive analytics | Two-hour room-temperature estimate, weather-informed pellet-use forecasts and estimated refilling/emptying dates |
| Diagnostics & resilience | Data freshness checks, alert history, service monitoring, backups and recovery workflows |
| AI-assisted analysis | Structured telemetry exports for diagnostics, including heating and water-heater electricity |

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

AI is used as an engineering assistant for development, diagnostics and the interpretation of structured telemetry. The project includes an AI Analyst export workflow that packages heating cycles, thermostat demand, temperature behavior, electricity accounting and data-quality context into a format suitable for further analysis.

The goal is to support evidence-based engineering decisions and explore predictive heating strategies. **AI-assisted analysis is not the same as autonomous safety-critical control.** The boiler controller retains its own protective logic.

## Project status

**Active personal project · Heating module V3.8.8 · December 2026**

| Status | Scope |
|---|---|
| Established foundation | Self-hosted infrastructure, heating acquisition, custom dashboards, storage, analytics and backup workflows |
| Latest prepared release | Responsive UI, room-temperature forecasts, consumption and cost charts, electricity accounting, personal animation preferences, weather effects and modal controls |
| Under active refinement | Sensor calibration, prediction validation, pump telemetry coverage, persistent accounting and live-device integration |

V3.8.8 is the latest prepared versioned dashboard release. It has been exercised in automated and browser-based tests; live deployment and restore verification are separate checks. Forecasts are estimates, not guaranteed future measurements. The home-energy module is designed to accept compatible metering hardware as the system expands.

## About the project

Gudrus Namas demonstrates how industrial engineering principles can be applied to consumer IoT: hardware integration, data acquisition, transparent analytics, maintainable software and reliable operations.

**Author:** Vilius Šerpetauskas — Production Engineer | Automation, IoT & AI-assisted Engineering

[LinkedIn](https://www.linkedin.com/in/vilius-%C5%A1erpetauskas-74266a225/)

---

*This is a public-facing project overview, not an installation guide or an open-source distribution of the operational system.*
