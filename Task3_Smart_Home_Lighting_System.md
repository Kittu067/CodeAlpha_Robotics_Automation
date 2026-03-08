# Smart Home Lighting Automation System

**Submitted by:** CodeAlpha Intern  
**Domain:** Robotics & Automation  
**Task:** Task 3 — Automation System Design  

---

## 1. System Overview

This document describes the design of an **automated smart home lighting system** that uses sensors, microcontrollers, and communication protocols to manage indoor and outdoor lighting intelligently. The system reduces energy consumption by up to 60% compared to manual lighting, improves security, and enhances occupant convenience.

### Core Objectives
- Automatically turn lights ON/OFF based on occupancy
- Adjust brightness based on ambient natural light levels
- Schedule-based and remote control via mobile app
- Emergency/security mode with motion-triggered lighting
- Energy monitoring and reporting

---

## 2. System Architecture

### Hardware Components

| Component | Model/Type | Function |
|---|---|---|
| Microcontroller | ESP32 (Wi-Fi + BLE) | Central controller |
| PIR Motion Sensor | HC-SR501 | Occupancy detection |
| Light Sensor (LDR) | BH1750 (I2C) | Ambient lux measurement |
| Relay Module | 4-channel 5V | Switch AC lighting loads |
| Smart Dimmer | TRIAC-based PWM | Brightness control |
| LED Smart Bulbs | RGB + CCT | Controllable lighting |
| Power Supply | 5V/3A SMPS | System power |
| Wi-Fi Router | 2.4GHz | Network connectivity |
| Mobile App | Flutter-based | User interface |
| Cloud Server | Firebase / MQTT Broker | Remote control & logging |

### Communication Protocols
- **Local:** I2C (sensors to ESP32), GPIO (relay control)
- **Network:** MQTT over Wi-Fi for cloud communication
- **User Interface:** REST API / Firebase Realtime Database

---

## 3. System Flowchart

```
┌─────────────────────────────────────┐
│          SYSTEM START               │
│    (Power ON / Boot ESP32)          │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│   Initialize Sensors & Wi-Fi        │
│   Connect to MQTT Broker            │
└──────────────────┬──────────────────┘
                   │
                   ▼
┌─────────────────────────────────────┐
│      Read Inputs (Every 500ms)      │
│  - PIR Motion Sensor                │
│  - BH1750 Lux Level                 │
│  - Time (RTC / NTP)                 │
│  - App/Cloud Commands               │
└──────────────────┬──────────────────┘
                   │
         ┌─────────┴──────────┐
         │                    │
         ▼                    ▼
  [Manual Override?]   [Schedule Active?]
     YES │                    │ YES
         ▼                    ▼
  Execute Manual       Execute Schedule
  Command (ON/OFF/    (Sunrise/Sunset/
   Dim/Color)          Custom Timers)
         │                    │
         └─────────┬──────────┘
                   │ NO (Auto Mode)
                   ▼
        ┌──────────────────────┐
        │  Motion Detected?    │
        │  (PIR Sensor)        │
        └──────┬───────────────┘
               │
        YES ◄──┤──► NO
        │              │
        ▼              ▼
  Start Occupancy   Is Light Currently ON?
  Timer (e.g. 5min)      │
        │          YES ◄─┤─► NO
        ▼          │          │
  Read Lux Level   ▼          ▼
        │    Timer Expired? Keep Light OFF
        │    YES │   NO │    (Save Energy)
        ▼        ▼      ▼
  Lux < 300?  Turn OFF Keep ON
  (Dark Room?)
  YES │  NO │
      ▼      ▼
  Turn ON  Keep OFF /
  Lights   Dim to 0%
      │
      ▼
  Calculate Brightness
  Target = (300 - Lux) / 300 × 100%
      │
      ▼
  Apply PWM Dimming
  to Smart Bulbs
      │
      ▼
  Log Event to Cloud
  (Timestamp, State,
   Energy Used)
      │
      ▼
  Send Status Update
  to Mobile App (MQTT)
      │
      ▼
  ┌──────────────┐
  │ Wait 500ms   │◄────────────────────────┐
  └──────┬───────┘                         │
         │                                 │
         ▼                                 │
  Any Alert Condition?                     │
  (Power Failure / Sensor Error)           │
  YES │                                    │
      ▼                                    │
  Send Push Notification ──────────────────┘
  to User App             (Return to Read Loop)
```

---

## 4. Circuit Description

### 4.1 Sensor Interface
The **BH1750** light sensor communicates via I2C protocol (SDA → GPIO21, SCL → GPIO22 on ESP32). It returns a 16-bit lux value ranging from 0 (complete darkness) to 65535 lux. The threshold for activating artificial lighting is set at **300 lux** (typical indoor comfort level).

The **HC-SR501 PIR sensor** outputs a digital HIGH signal (3.3V) when infrared motion is detected. It connects to a digital GPIO pin (GPIO14) with an internal pull-down resistor. Sensitivity and time delay are adjustable via onboard potentiometers.

### 4.2 Relay Control
The 4-channel relay module is driven by the ESP32's GPIO pins through a ULN2003 transistor array (to handle sufficient current). Each relay channel controls one lighting circuit (e.g., Living Room, Bedroom, Kitchen, Outdoor). The relay is configured in **Normally Open (NO)** mode for fail-safe operation — lights default to OFF if the controller fails.

### 4.3 Dimming Control
PWM dimming is achieved via a TRIAC-based phase-cut dimmer circuit. The ESP32 generates a 50Hz-synchronized PWM signal, and the TRIAC fires at a controlled phase angle to reduce average power delivered to incandescent/LED bulbs. Brightness is mapped linearly from 0% (GPIO LOW) to 100% (full phase, GPIO HIGH 50Hz sync).

### 4.4 Power Supply
The 5V/3A SMPS (Switch Mode Power Supply) provides regulated 5V DC from 220V AC mains. The ESP32 requires 3.3V (provided by its onboard LDO regulator). The relay coils and PIR sensor operate at 5V directly.

---

## 5. Software Logic (Pseudocode)

```python
# Main Control Loop - Smart Home Lighting System

THRESHOLD_LUX = 300       # Lux below which lights activate
OCCUPANCY_TIMEOUT = 300   # Seconds before lights turn off (5 min)
last_motion_time = 0

while True:
    # Read sensors
    lux = read_BH1750()
    motion = read_PIR()
    current_time = get_ntp_time()
    app_command = check_mqtt_queue()

    # Priority 1: Manual override from app
    if app_command:
        execute_command(app_command)
        continue

    # Priority 2: Scheduled automation
    if is_in_schedule(current_time):
        execute_schedule(current_time)
        continue

    # Priority 3: Auto mode
    if motion:
        last_motion_time = current_time

    occupied = (current_time - last_motion_time) < OCCUPANCY_TIMEOUT

    if occupied and lux < THRESHOLD_LUX:
        brightness = int((THRESHOLD_LUX - lux) / THRESHOLD_LUX * 100)
        set_lights(ON, brightness)
    else:
        set_lights(OFF)

    # Log and update
    log_to_cloud(lux, motion, brightness, current_time)
    publish_status_mqtt()

    sleep(0.5)  # Poll every 500ms
```

---

## 6. Energy Savings Analysis

| Scenario | Traditional Lighting | Smart Lighting | Savings |
|---|---|---|---|
| Room unoccupied (8 hrs/day) | 100% power | 0% (auto OFF) | 100% |
| Bright daytime (> 300 lux) | 100% power | 0% (sensor OFF) | 100% |
| Partial light (150 lux) | 100% power | 50% brightness | 50% |
| **Estimated Monthly** | **30 kWh** | **12 kWh** | **~60%** |

---

## 7. Future Enhancements

- **Voice control integration** (Amazon Alexa / Google Home)
- **Machine learning** to predict occupancy patterns and pre-adjust lighting
- **Multi-zone color temperature** control for circadian rhythm support
- **Fault detection** using current sensors to detect burnt bulbs
- **Solar panel integration** for off-grid smart lighting

---

## 8. References

1. ESP32 Technical Reference Manual. Espressif Systems, 2023.
2. ROHM Semiconductor. BH1750 Digital Light Sensor Datasheet.
3. Texas Instruments. ULN2003A High-Voltage, High-Current Darlington Arrays.
4. MQTT Protocol Specification v5.0. OASIS Standard, 2019.
5. Hasan, A.S.M.M., et al. (2019). IoT-Based Smart Home Lighting Control. *IEEE Access*.
