# FarmGuard: Framework & Workflow

This document describes the end-to-end logic of the FarmGuard framework (originally presented as a 2D flowchart; see [`images/original-framework-slide.png`](images/original-framework-slide.png)).

## 3D framework

![FarmGuard 3D system framework](images/framework-3d.png)

| # | Station | Maps to the framework slide |
|---|---|---|
| 1 | Farmer & wearable | *Farmer → Initialization → Set threshold values / Start system setup*; configure geofencing, define thresholds, establish GSM/LoRaWAN, calibrate sensors |
| 2 | Multi-sensor collection | *Collect data from sensors*: heart rate, motion, environment, location |
| 3 | Edge processing | *Data collection → Local data processing*; timestamp and data packet; *Check geofencing*; *Analyze collected data* |
| 4 | Alert decision engine | Geofencing, Health, Fall and Environmental alerts → *Decision & communication* |
| 5 | Notification gateway | *Notification procedure*: send SMS, mobile-app notification, emergency contacts |
| 6 | Cloud server / event DB | *Receive incoming data packets and alerts; log; update system logs* |
| 7 | Predictive analytics | *Using AI / ML*: identify patterns of potential threats; generate preventive actions |
| 8 | Mobile app | *User interface*: preventive recommendations, summary of activities and alerts, heatmaps and trends |

## Phase 1: Initialization

```mermaid
flowchart TD
    F([Farmer]) --> I[Initialization]
    I --> T[Set threshold values<br/>Low / Medium / High]
    I --> S[Start system setup]
    T --> G[Configure geofencing parameters<br/>secure-area limits]
    T --> D[Define thresholds<br/>abnormal heart rate, dangerous gas,<br/>high/low temperature, fall detection]
    S --> C[Establish GSM / LoRaWAN communication]
    S --> K[Calibrate sensors<br/>motion, environmental, heart rate, GPS]
```

## Phase 2: Continuous monitoring

```mermaid
flowchart TD
    DC[Data collection] --> R[Read heart rate, motion,<br/>environment, get location]
    DC --> P[Timestamp and data packet]
    P --> LP[Local data processing]
    LP --> CG[Check geofencing]
    LP --> AC[Analyze collected data]
    CG --> Q1{Location outside<br/>secure zone?}
    AC --> Q2{Heart rate outside<br/>normal range?}
    AC --> Q3{Motion indicates fall /<br/>abnormal movement?}
    AC --> Q4{Environmental data exceeds<br/>thresholds?}
    Q1 -- Yes --> A1[Geofencing alert]
    Q2 -- Yes --> A2[Health alert]
    Q3 -- Yes --> A3[Fall alert]
    Q4 -- Yes --> A4[Environmental alert]
    A1 & A2 & A3 & A4 --> DEC[Decision & communication]
```

## Phase 3: Alert & notification

```mermaid
sequenceDiagram
    participant W as Wearable (edge)
    participant N as GSM / LoRaWAN
    participant F as Farmer app
    participant E as Emergency contacts
    participant C as Cloud / event DB
    W->>W: Detect condition, generate alert message
    W->>N: Alert message
    par Notification procedure
        N-->>F: SMS + app notification
        N-->>E: Emergency contact alert
    end
    N->>C: Data packets & alerts
    C->>C: Log incoming data and alerts
    W->>C: Update system logs
```

### Alert message format

Every alert carries the same four fields:

| Field | Example |
|---|---|
| **Alert type** | Geofencing alert |
| **Current location** | 9.8721° N, 7.9514° E *(illustrative)* |
| **Timestamp** | 07:48:12 WAT |
| **Sensor data** | HR 121 bpm · Running · 29 °C |

## Phase 4: Learning & prevention

```mermaid
flowchart LR
    DB[(Cloud event database)] -- Using AI / ML --> PA[Predictive analytics]
    PA --> PT[Identify patterns of potential threats]
    PA --> PR[Generate preventive actions]
    PT --> UI[Mobile app: heatmaps & trends]
    PR --> UI2[Mobile app: preventive recommendations]
```

The app also shows a **summary of the farmer's activities and alerts**.

## Alert types at a glance

| Alert | Trigger | Typical response |
|---|---|---|
| **Geofencing** | Location outside the predefined secure zone | Call the farmer; share live location with responders |
| **Health** | Heart rate outside the normal range | Contact the farmer; alert emergency contacts / medical help |
| **Fall** | Motion data indicates a fall or abnormal movement | Check on the farmer; dispatch help if no response |
| **Environmental** | Gas or temperature beyond thresholds | Warn the farmer to move to safety |
