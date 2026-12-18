# FarmGuard: System Architecture

FarmGuard is organised as **six layers**. Data flows **upward** (readings → alerts → insights); configuration such as thresholds and geofence settings flows **downward**.

![FarmGuard 3D layered architecture](images/architecture-3d.png)

> The six-layer grouping is a reference design derived from the FarmGuard framework slide. Specific hardware parts and cloud vendors are intentionally not prescribed.

## Layer-by-layer

### L1. Perception layer (wearable sensors)
| Component | Role |
|---|---|
| Heart-rate sensor | Detects abnormal heart rate (health alert). |
| Motion sensor | Detects falls and abnormal movement (fall alert). |
| Environmental sensors | Measure gas concentration and temperature (environmental alert). |
| GPS | Provides location for the geofence and for the alert message. |

All sensors are **calibrated during system set-up**.

### L2. Edge layer (local data processing)
| Component | Role |
|---|---|
| Microcontroller / processing unit | Runs the on-device logic. |
| Timestamp & packetizer | Wraps readings (timestamp, heart rate, motion, environment, location) into a data packet. |
| Geofence check | Is the location outside the predefined secure zone? |
| Threshold analysis | Is heart rate out of range? Does motion indicate a fall? Do environmental readings exceed thresholds? |
| Decision & communication | Produces the alert and builds the alert message. |

### L3. Connectivity layer
| Component | Role |
|---|---|
| GSM / GPRS | Delivers SMS alerts. |
| LoRaWAN | Long-range, low-power link for remote farms. |
| Gateway / uplink | Carries data packets and alerts to the cloud. |

### L4. Cloud & data layer
| Component | Role |
|---|---|
| Cloud server | Receives incoming data packets and alerts. |
| Event database | Stores events for history and analysis. |
| System logs | Updated on every decision and communication step. |

### L5. Intelligence layer (AI / ML)
| Component | Role |
|---|---|
| Predictive analytics | Learns from logged events. |
| Threat-pattern identification | Finds recurring patterns of potential threats (where, when, what kind). |
| Preventive-action generator | Produces recommendations for the farmer. |

### L6. Application layer
| Component | Role |
|---|---|
| FarmGuard mobile app | Shows alerts, activity summary, heatmaps, trends and recommendations. |
| SMS alert | Text message to the farmer and contacts. |
| Emergency contacts | People notified automatically when an alert fires. |

## Logical view

```mermaid
flowchart LR
    subgraph L1[Perception: wearable]
      HR[Heart-rate]:::s --- MO[Motion]:::s --- EN[Gas / Temp]:::s --- GP[GPS]:::s
    end
    subgraph L2[Edge: on-device]
      PK[Timestamp + data packet] --> GF{Outside secure zone?}
      PK --> AN{Thresholds exceeded?}
    end
    subgraph L3[Connectivity]
      GSM[GSM / GPRS]
      LORA[LoRaWAN]
    end
    subgraph L4[Cloud & data]
      DB[(Event database)]
    end
    subgraph L5[Intelligence]
      ML[AI / ML analytics] --> PAT[Threat patterns] --> ACT[Preventive actions]
    end
    subgraph L6[Application]
      APP[Mobile app]
      SMS[SMS]
      EC[Emergency contacts]
    end
    L1 --> PK
    GF -- yes --> AL[Alert message]
    AN -- yes --> AL
    AL --> GSM & LORA
    GSM --> SMS & EC
    LORA --> DB
    GSM --> APP
    DB --> ML
    ACT --> APP
    classDef s fill:#e6f6ec,stroke:#1eaa4e;
```

## Design principles

1. **Edge first.** Safety-critical decisions are made on the device so they work offline.
2. **Redundant alerting.** Multiple channels are triggered together.
3. **Rural-ready connectivity.** GSM and LoRaWAN are used instead of relying on mobile data only.
4. **Standard alert payload.** Alert type, location, timestamp and sensor data in every message.
5. **Learn and prevent.** Everything is logged so analytics can reduce future risk.
6. **Configurable.** Thresholds and geofence are set per farmer and per farm.

## Non-functional considerations (for the implementation team)

| Area | Consideration |
|---|---|
| **Power** | Wearable battery life drives sensing and transmission intervals. |
| **Robustness** | Dust, rain, heat and rough handling in the field. |
| **Privacy & security** | Health and location data are sensitive; encrypt in transit and at rest, minimise data, get consent. |
| **Reliability** | Local buffering when links are down; alert retries; battery and signal status in the app. |
| **Accuracy** | Tune thresholds and fall detection to limit false alarms. |
| **Usability** | Simple app, local-language support, low-literacy-friendly design. |
