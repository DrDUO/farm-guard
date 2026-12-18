# Nigeria Case Study: FarmGuard in a Real-Life Scenario

> **Illustrative scenario.** The farmer, farm, coordinates and readings below are **fictional** and exist only to show how FarmGuard works in practice. The interface screenshots are conceptual mockups.

## Context

Agriculture in Nigeria is carried out largely on small and medium farms, many in rural areas where help can be far away and mobile coverage is inconsistent. Farmers often work alone or in small groups, early in the morning or late in the day, and may face security threats, health emergencies, falls on uneven ground, and harsh heat. These are exactly the conditions FarmGuard is designed for: **local processing**, **GSM / LoRaWAN** communication and **multi-channel alerting**.

**Our fictional farmer:** *Musa Adamu*, a maize farmer on *Kachia Farm, Kaduna State*. He wears the FarmGuard band; his sister and a neighbour are registered emergency contacts, and a farm cooperative contact is the third.

---

## Scenario 1: Live monitoring (07:12)

![Screenshot 1: live safety dashboard](images/screenshot-1-live-safety-dashboard.png)

Musa starts work. During initialization the geofence around his maize plots and his thresholds were set. The app shows:

- **"You are safe"**: inside the secure zone, all sensors normal.
- **Live vitals**: heart rate, activity (*walking*, no fall detected), environment (temperature, gas) and device status (battery, LoRaWAN signal).
- **Live location** on a map with the geofence boundary and distance to it.

**Why it matters:** the farmer and his family get continuous reassurance. Data keeps flowing over LoRaWAN even where mobile data is weak.

---

## Scenario 2: Emergency alert & response (07:48)

![Screenshot 2: geofence alert and response](images/screenshot-2-geofence-alert-response.png)

Musa's location moves beyond the boundary, with a raised heart rate and running motion. FarmGuard:

1. **Detects it on the device.** *Is location outside the predefined secure zone? Yes.*
2. **Raises a Geofencing alert** and builds the alert message: **type, current location, timestamp, sensor data**.
3. **Notifies** the farmer's app, sends an **SMS**, and alerts **all emergency contacts** at the same time (the *notification procedure*).
4. **Logs** the packet and alert to the cloud.
5. Gives responders **one-tap actions**: *Call emergency contact* or *Share location*.

**Why it matters:** contacts learn *what* happened, *where* and *when*, with the farmer's heart rate and motion, within moments, without anyone having to raise the alarm manually.

---

## Scenario 3: Predictive insights (18:20)

![Screenshot 3: predictive insights](images/screenshot-3-predictive-insights.png)

That evening, cloud analytics reviews the last 30 days of events:

- **Risk heatmap** shows a recurring high-risk area (*Zone C*) near the north boundary.
- **Alerts-per-week trend** shows when risk peaked.
- **Preventive recommendations** turn patterns into advice, for example: avoid Zone C after 17:00, start field work before 10:00 during heat-stress periods, and work in pairs on the slope.

**Why it matters:** the system moves from *reacting* to *preventing*. Farmers and cooperatives can change routines before the next incident.

---

## How the scenarios map to the framework

| Scenario | Framework stations | Key idea |
|---|---|---|
| 1. Live monitoring | 1 → 2 → 3 → 8 | Continuous sensing and local checks; status shown in the app |
| 2. Emergency alert | 3 → 4 → 5 → 6 → 8 | Edge detection → alert message → SMS / app / contacts → cloud log |
| 3. Predictive insights | 6 → 7 → 8 | AI / ML on logged events → patterns, heatmaps, preventive actions |

## Suggested field-validation plan

1. **Pilot** with a small group of farmers on one or two farms.
2. **Measure** alert delivery time, false-alarm rate, battery life and coverage (GSM and LoRaWAN) on real terrain.
3. **Gather feedback** on comfort, language, literacy and trust.
4. **Protect data**: obtain informed consent, minimise personal data and secure storage.
5. **Iterate** thresholds and geofences with farmers and local security / health partners.
