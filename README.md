<div align="center">

# 🛡️ FarmGuard

### A wearable device for enhancing farmers' safety and security in Nigeria

*Sense · Process at the edge · Alert · Notify · Learn in the cloud · Prevent*

![FarmGuard 3D system framework](docs/images/framework-3d.png)

</div>

---

## What is FarmGuard?

FarmGuard is a **wearable safety and security system for farmers**. A device worn by the farmer continuously monitors **heart rate, movement, the surrounding environment and GPS location**. If something is wrong, such as the farmer leaving the safe zone, a health emergency, a fall, or dangerous gas or temperature, FarmGuard **raises an alert within the device itself** and notifies the farmer, family and emergency contacts through **SMS, mobile-app notification and emergency calls**.

Every event is logged to a cloud database where **AI / ML predictive analytics** finds patterns of potential threats and generates **preventive recommendations**, shown to the farmer as heatmaps, trends and advice in the FarmGuard mobile app.

> Many Nigerian farms are remote, far from help and often beyond reliable mobile coverage. FarmGuard is designed around that reality: processing happens **locally on the device**, and communication uses **GSM and LoRaWAN**.

## Key features

| | Feature | What it does |
|---|---|---|
| 📍 | **Geofencing** | The farmer defines a secure area; leaving it triggers an immediate geofencing alert. |
| ❤️ | **Health monitoring** | Heart-rate readings outside the normal range raise a health alert. |
| 🧍 | **Fall & abnormal-motion detection** | Motion data identifies falls or abnormal movement. |
| 🌡️ | **Environmental alerts** | Dangerous gas concentrations and high/low temperature are flagged. |
| ⚙️ | **Configurable thresholds** | Low / medium / high limits are set at initialization. |
| 🧠 | **Edge (local) processing** | Data is timestamped, packaged and analysed on the device, so alerts don't wait on the internet. |
| 📡 | **Dual connectivity** | GSM/GPRS for SMS and LoRaWAN for long-range, low-power links. |
| 🔔 | **Multi-channel notification** | SMS, mobile-app push and emergency contacts, all driven by one alert message. |
| ☁️ | **Cloud event database** | Logs every data packet and alert for auditing and analysis. |
| 📊 | **Predictive analytics (AI / ML)** | Identifies threat patterns and generates preventive actions. |
| 📱 | **Farmer mobile app** | Alerts, activity summary, risk heatmaps and trends. |

## Repository contents

This repository is **documentation-only**; it intentionally contains no source code.

```
FarmGuard/
├── README.md                          ← you are here
└── docs/
    ├── 01-project-overview.md         ← descriptive analysis: what FarmGuard is & unique features
    ├── 02-system-architecture.md      ← 3D layered architecture + component detail
    ├── 03-framework-and-workflow.md   ← end-to-end workflow, decision logic, alert message format
    ├── 04-nigeria-case-study.md       ← real-life scenario walkthrough with 3 interface screenshots
    └── images/
        ├── framework-3d.png                         ← 3D system framework
        ├── architecture-3d.png                      ← 3D layered architecture
        ├── screenshot-1-live-safety-dashboard.png   ← interface screenshot 1
        ├── screenshot-2-geofence-alert-response.png ← interface screenshot 2
        ├── screenshot-3-predictive-insights.png     ← interface screenshot 3
        └── original-framework-slide.png             ← original 2D framework from the project slides
```

## Design at a glance

### 3D layered architecture

![FarmGuard 3D layered architecture](docs/images/architecture-3d.png)

### Interface in a real-life Nigerian scenario

| 1 · Live monitoring | 2 · Emergency alert | 3 · Predictive insights |
|:---:|:---:|:---:|
| ![Live safety dashboard](docs/images/screenshot-1-live-safety-dashboard.png) | ![Geofence alert](docs/images/screenshot-2-geofence-alert-response.png) | ![Predictive insights](docs/images/screenshot-3-predictive-insights.png) |

Read the full story in [`docs/04-nigeria-case-study.md`](docs/04-nigeria-case-study.md).

## Read more

1. [Project overview & unique features](docs/01-project-overview.md)
2. [System architecture](docs/02-system-architecture.md)
3. [Framework & workflow](docs/03-framework-and-workflow.md)
4. [Nigeria case study](docs/04-nigeria-case-study.md)

## Notes on the visuals

- The 3D framework, architecture and interface images are **conceptual design renders** created for presentation. They are not photographs of a finished product.
- All names, locations, coordinates and readings shown in the interface screenshots (e.g. *Musa Adamu*, *Kachia Farm*) are **fictional and illustrative**.
- The framework and workflow come directly from the FarmGuard project slides. The component groupings in the architecture are a **reference design** derived from that framework; specific hardware parts are left open for the implementation team.

## Author & contact

- Author: _Dosumu Ololade_
- Contact: _dosumuololade.u@gmail.com_

## License
_© DUO. All Rights Reserved_
