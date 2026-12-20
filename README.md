# MargPulse 2.0

**Every Second Matters. Every Life Matters.**

MargPulse is an interactive highway safety copilot and golden-hour emergency response prototype built for the **Road Safety Hackathon 2027** (RBG Labs / IITM CoERS submission). It demonstrates collision prevention, night-time hazard detection, offline-first emergency telemetry, and coordinated ambulance/trauma-centre response in a self-contained single-page web application.

## Live Site

Once GitHub Pages is enabled for the `main` branch (`/ (root)`), the site is served at:

https://snazzy3140q.github.io/MargPulse2.0/

## Features

- **Simulation Centre**: Eight guided demonstration scenarios (overspeeding prevention, night-time pedestrian risk, two-wheeler collision, offline SMS fallback, hospital capacity failure, false-alarm cancellation, ambulance unavailability, and no-network SOS queuing) plus a one-click end-to-end demo.
- **Driver Copilot**: Interactive speed gauge, NH-48 schematic highway monitor with configured blackspots, voice alerts via the Web Speech API, near-miss reporting, and optional browser Geolocation inspection.
- **Night Vision & Collision Risk**: Time-to-collision (`TTC = Distance ÷ Closing speed`) simulation for pedestrians and two-wheelers, with an optional browser camera preview.
- **Offline SOS Protocol (`MP-SOS`)**: Encodes and decodes compact (< 60 ASCII bytes) emergency telemetry payloads (`MP-SOS|lat,lon|speed|impact|vehicle|rollover`) and simulates online, SMS-fallback, and offline-queued delivery modes.
- **Emergency Control Room**: Tracks active incidents, calculates a demonstration severity score (0–100), recommends ambulances and hospitals, and logs a timestamped dispatch audit trail.
- **Ambulance & Hospital Management**: Toggle fictional ALS/BLS ambulance availability and modify hospital bed counts, readiness, and capability flags (CT, ICU, blood bank) to see live recommendation updates.
- **Bystander Assistance**: General emergency guidance in English, Tamil (`தமிழ்`), and Hindi (`हिन्दी`) with read-aloud support.
- **Road Safety Analytics**: Local session metrics, severity and vehicle distributions, near-miss concentration by blackspot, and CSV report export (`MargPulse-Demo-Report.csv`).
- **System Settings**: Connectivity simulation controls, browser API readiness checks, and local storage reset.

## Running Locally

No build step or backend is required.

1. Clone the repository:
   ```bash
   git clone https://github.com/Snazzy3140Q/MargPulse2.0.git
   ```
2. Open `index.html` in any modern web browser (or serve the folder over HTTPS/localhost if testing Geolocation or Camera APIs).

## Project Structure

- `index.html` — Complete standalone web application (HTML, CSS, and JavaScript).
- `README.md` — Project overview and usage guide.

## Disclaimer

This is an independent hackathon demonstration prototype. All incidents, road blackspots, ambulances, and hospitals are fictional. It is **not** an authorized emergency dispatch service or a clinically validated medical device. In a real emergency in India, call **112**.
