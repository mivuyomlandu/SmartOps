# SmartOps — IoT Predictive Maintenance Dashboard

End-to-end IoT pipeline that simulates a machine temperature sensor, ingests readings through a Python serial bridge, evaluates them against a critical threshold via a Node.js REST API, persists them to MySQL, and visualizes them on a live browser dashboard with a flashing alert on critical events.

## Architecture

    Potentiometer → Arduino (ADC) → USB Serial → Python Bridge
        → POST /api/telemetry → Express API → MySQL
        ← GET /api/telemetry ← Express API ← Dashboard (Chart.js polling)

### Layers

| Layer    | Technology             | Responsibility                                |
|----------|------------------------|-----------------------------------------------|
| Edge     | Arduino C++            | Read A0, map to °C, emit `TEMP:<value>`       |
| Ingest   | Python (PySerial)      | Parse serial, POST JSON, retry on failure     |
| API      | Node.js + Express      | Validate, classify status, persist, serve     |
| Storage  | MySQL (InnoDB)         | Time-series telemetry + indexes               |
| UI       | Vanilla JS + Chart.js  | Poll API, render chart, flash critical alert  |

### Why this architecture is scalable

- **Each layer is independently deployable and swappable.** The Python bridge can be replaced with an MQTT subscriber or an ESP32 publishing over Wi-Fi without touching the API. The API is stateless — all state lives in MySQL — so it can run as N replicas behind a load balancer. The frontend is decoupled via REST, so it can be served from a CDN or a separate host.
- **The API is the single ingest boundary.** Every write goes through `POST /api/telemetry`, which means validation, threshold classification, authentication, and rate limiting all live in one testable place.
- **Append-only time-series storage.** Telemetry rows are never updated in place; the table is optimized for inserts and indexed for the two hot queries ("last N readings for device X" and "any critical in the last minute").

## Repository Layout

    SmartOps/
    ├── arduino/          # Arduino C++ sensor sketch
    ├── bridge/           # Python serial → HTTP bridge
    ├── api/              # Node.js/Express API + dashboard
    ├── db/               # MySQL schema
    ├── .gitignore
    └── README.md

## Status

> 🚧 Under active development. Setup instructions will be added as each layer is built.

| Section | Status |
|---|---|
| Architecture plan | ✅ Done |
| Database schema | ⬜ |
| Arduino sensor code | ⬜ |
| Python serial bridge | ⬜ |
| Node.js API | ⬜ |
| Frontend dashboard | ⬜ |
| Final README + interview notes | ⬜ |