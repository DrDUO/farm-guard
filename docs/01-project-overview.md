# FarmGuard: Project Overview & Descriptive Analysis

## 1. What FarmGuard is

**FarmGuard** is a wearable device and supporting software platform that protects farmers in Nigeria. It combines **on-body sensing**, **local intelligence**, **wireless alerting** and **cloud analytics** into one system whose purpose is simple: *help a farmer in trouble get help quickly, and help farmers avoid trouble in the first place.*

Working alone or in remote fields, a farmer faces risks of several kinds at once: losing their way or being taken away from the farm, a sudden health problem, a fall, or exposure to harmful gas or extreme temperature. FarmGuard watches for all of them continuously and responds automatically.

## 2. The problem it addresses

| Challenge | Why it matters for farmers |
|---|---|
| **Remote, isolated work** | Farms are often far from neighbours, clinics and security services, so help is slow to arrive. |
| **No one is watching** | An incident may go unnoticed for hours if the farmer is working alone. |
| **Patchy connectivity** | Reliable mobile data is not guaranteed in rural areas, so cloud-only solutions can fail exactly when needed. |
| **Multiple risk types** | Security, health, falls and environmental hazards are normally handled by different tools, if at all. |
| **Reactive, not preventive** | Without data, the same incidents repeat in the same places and at the same times. |

## 3. How it works (summary)

1. **Initialization.** The farmer sets threshold values (low / medium / high), configures geofencing parameters for the secure area, and the system establishes GSM / LoRaWAN communication and calibrates the sensors.
2. **Data collection.** The wearable reads heart rate, motion, environmental data and GPS location, then bundles them into a timestamped data packet.
3. **Local data processing.** On the device, FarmGuard checks the geofence and analyses the data: *Is the heart rate outside the normal range? Does motion indicate a fall or abnormal movement? Do environmental readings exceed thresholds?*
4. **Decision & communication.** Any "yes" produces an alert (Geofence, Health, Fall or Environmental). An alert message is generated with the **alert type, current location, timestamp and sensor data**.
5. **Notification.** The message is sent by **SMS**, **mobile-app notification** and to **emergency contacts**.
6. **Cloud logging.** Data packets and alerts are logged to a cloud server / event database.
7. **Predictive analytics.** AI / ML identifies patterns of potential threats and generates preventive actions.
8. **User interface.** The farmer's app shows preventive recommendations, a summary of activities and alerts, and heatmaps and trends for potential risks.

![FarmGuard 3D system framework](images/framework-3d.png)

## 4. Unique features

### 4.1 One wearable, four kinds of protection
Most tools cover one risk. FarmGuard covers **location (geofence), health (heart rate), motion (falls and abnormal movement) and environment (gas and temperature)** in a single device and a single alert pipeline.

### 4.2 Intelligence at the edge
Threshold and geofence checks run **locally on the device**. An alert can be generated even when there is no internet connection, which is essential in rural settings.

### 4.3 Built for rural connectivity
FarmGuard uses **GSM** (for SMS delivery) and **LoRaWAN** (long-range, low-power) rather than depending on mobile data alone.

### 4.4 A rich, standard alert message
Every alert carries the same four pieces of information: **alert type, current location, timestamp and sensor data**. Responders know *what* happened, *where* and *when*, and what the farmer's body and surroundings were showing.

### 4.5 Multi-channel, simultaneous notification
SMS, app notification and emergency contacts are triggered together from one alert. If one channel is unavailable, the others still work.

### 4.6 Configurable to each farmer and farm
Thresholds and geofence boundaries are set at initialization, so the same system works for a small plot or a large farm and for different health profiles.

### 4.7 From reaction to prevention
Logged events feed **AI / ML predictive analytics** that identify threat patterns and produce **preventive recommendations**, delivered as heatmaps, trends and advice. Alerts help in the moment; analytics help avoid the next one.

### 4.8 Designed for the farmer, not the engineer
The mobile app presents the farmer's status, alerts and advice in a simple, visual way (see the [case-study screenshots](04-nigeria-case-study.md)).

## 5. Who benefits

| Stakeholder | Benefit |
|---|---|
| **Farmers** | Faster help, continuous health and safety monitoring, practical advice to avoid risk. |
| **Families & emergency contacts** | Immediate notification with an exact location. |
| **Farming communities / cooperatives** | Shared understanding of where and when risks occur. |
| **Researchers & policy makers** | Anonymised event data to study rural safety patterns and plan interventions. |

## 6. Summary

FarmGuard turns a wearable into a **personal safety net for the farmer**: it detects problems locally, alerts people instantly through several channels, and learns from every event to help prevent the next one. It is designed from the start for the realities of farming in Nigeria.
