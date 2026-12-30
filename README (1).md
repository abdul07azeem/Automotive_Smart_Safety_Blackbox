<div align="center">
 
# 🚗 Automotive Smart Safety Black Box
 
**An embedded event data recorder with automatic crash detection and emergency notification**
 
![Platform](https://img.shields.io/badge/platform-Raspberry%20Pi%20Zero%202%20W-c51a4a)
![Language](https://img.shields.io/badge/language-Python%203-3776ab)
![Status](https://img.shields.io/badge/status-prototype-orange)
![Award](https://img.shields.io/badge/TEXPLORE%202025-1st%20place-gold)
 
[▶ Demo](#demonstration) · [System operation](#system-operation) · [Hardware architecture](#hardware-architecture) · [Results](#validation-and-test-results)
 
<img src="media/prototype.png" alt="Prototype on a model chassis" width="800">
 
</div>
 
---
 
## Table of contents
 
- [Overview](#overview)
- [Motivation and problem statement](#motivation-and-problem-statement)
- [Key features](#key-features)
- [Demonstration](#demonstration)
- [System operation](#system-operation)
- [Hardware architecture](#hardware-architecture)
- [Validation and test results](#validation-and-test-results)
- [Known limitations](#known-limitations)
- [Team](#team)
 
## Overview
 
The Automotive Smart Safety Black Box is an embedded **event data recorder (EDR)** built on the Raspberry Pi Zero 2 W. It continuously monitors vehicle motion through an **inertial measurement unit (IMU)**. On detecting an impact, it preserves pre-event and post-event video, acquires the vehicle's **GNSS position**, and notifies an emergency contact over the **GSM network**, with no driver intervention.
 

 
## Motivation and problem statement
 
After a road accident, help can arrive late because nobody knows it happened or where. Later, there is often no reliable record to show what led to it. Airbags protect passengers but alert no one, and GPS trackers report location but do not detect crashes. We wanted one low-cost unit that records the evidence and calls for help.
 
## Key features
 
| | Feature | What it does |
|---|---|---|
| 💥 | Impact detection | Threshold-based detection on MPU6050 acceleration data |
| 🎥 | Pre-event recording | Circular (ring) buffer retains footage preceding the trigger |
| 📍 | Geolocation | NEO-6M receiver supplies latitude and longitude |
| 📞 | Emergency notification | Automated voice call and SMS with a map link |
| 🔒 | Data Security | Stores the clip as an encrypted `.bin` file (Using Basic XOR Operation with a secret key) |
 

## System operation
 
The firmware behaves as a two-state machine: **monitoring** (nominal driving) and **emergency** (event triggered).
 
```mermaid
flowchart TD
    A[Power on and initialise] --> B[Monitor: camera fills rolling buffer]
    B --> C{Impact detected by MPU6050?}
    C -- No --> B
    C -- Yes --> D[Keep pre-crash buffer]
    D --> E[Read GPS location]
    E --> F[Call and SMS emergency contact]
    F --> G[Finish recording]
    G --> H[Encrypt video]
    H --> I[Save .bin file to microSD]
```
 
> 📷 **Image space:** Block diagram
 
<!-- Add the file, then move this line out of the comment:
![Block diagram](media/block-diagram.png)
-->
 
### 1. Power-on and peripheral initialisation
 
The 12 V battery feeds an LM2596 **DC-DC buck converter**, which provides a regulated rail of about 4 V for the GSM module. The Pi runs from a separate 5 V supply. The program then starts the camera and sensors and waits for them to be ready.
 
 
### 2. Continuous monitoring and pre-event buffering
 
While driving, the camera records into a **circular buffer**: a fixed-size, first-in first-out store. The newest footage overwrites the oldest, so memory use stays constant.
 
```
time ------------------------------------------->
[old, overwritten] [ last ~10 s held in buffer ] <- live camera
```
 
This means the moments *before* a crash are already captured when the crash happens, and ordinary driving does not fill the microSD card.
 
> 📷 **Image space:** Circular buffer illustration
 
<!-- Add the file, then move this line out of the comment:
![Circular buffer illustration](media/circular-buffer.png)
-->
 
### 3. Impact detection
 
The MPU6050 is a **6-axis IMU** (3-axis accelerometer and 3-axis gyroscope) read over the **I²C bus**. When acceleration exceeds the configured threshold, the event trigger fires and the system enters emergency mode. Measured **detection latency** was about 1 second.
 
Threshold selection is a trade-off: a low value raises the **false-positive** rate (potholes, hard braking), while a high value risks **false negatives** (missed impacts).
 
> 📷 **Image space:** MPU6050 readings during a test impact
 
<!-- Add the file, then move this line out of the comment:
![MPU6050 readings during a test impact](media/crash-detection.png)
-->
 
### 4. Event data capture
 
On a trigger, the buffered pre-crash footage (8–10 s measured) is kept, and recording continues so that the post-crash footage of 15-20 seconds is included. The saved clip is 30 s long in total.
 
 
### 5. Geolocation and emergency notification
 
The NEO-6M streams **NMEA sentences** to the Pi over **UART**. The Pi then drives the SIM800L with **AT commands** over a serial link to place a call and transmit this SMS:
 
```
ACCIDENT ALERT !!
A crash has been detected.
Location: <latitude>, <longitude>
Google Maps: https://maps.google.com/?q=<latitude>,<longitude>
Please send help immediately.
```
 
The call draws attention at once, and the message gives responders a map link. The **end-to-end alert latency** was about 13 seconds.
 
> 📷 **Image space:** SMS and incoming call on the phone (blur phone numbers)
 
<!-- Add the file, then move this line out of the comment:
![SMS and incoming call on the phone (blur phone numbers)](media/alert.jpg)
-->
 
### 6. Encryption and non-volatile storage
 
After recording finishes, the video is encrypted and written to `encrypted_video.bin`, so it cannot be opened directly in a media player.
 
> 📷 **Image space:** Console output of a full crash run
 
<!-- Add the file, then move this line out of the comment:
![Console output of a full crash run](media/console-output.png)
-->
 
### 7. Data retrieval and decryption
 
An authorised user applies the key to recover the video. XOR is symmetric, so the same operation and key both encrypt and decrypt:
 
```
original  XOR key = encrypted
encrypted XOR key = original
```
 
> 📷 **Image space:** Encrypted file and recovered video
 
<!-- Add the file, then move this line out of the comment:
![Encrypted file and recovered video](media/decryption.png)
-->
 
### Event sequence diagram
 
```mermaid
sequenceDiagram
    participant IMU as MPU6050
    participant Pi as Raspberry Pi
    participant GPS as NEO-6M
    participant GSM as SIM800L
    participant SD as microSD
    IMU->>Pi: Acceleration spike
    Pi->>GPS: Read location
    GPS-->>Pi: Latitude, longitude
    Pi->>GSM: Call contact
    Pi->>GSM: Send SMS with map link
    Pi->>Pi: Finish recording and encrypt
    Pi->>SD: Save encrypted_video.bin
```
 
## Hardware architecture
 
| Component | Interface | Purpose |
|---|---|---|
| Raspberry Pi Zero 2 W | – | Main controller |
| Pi Camera Rev 1.3 (OV5647, 5 MP) | CSI | Video |
| MPU6050 | I²C | Acceleration and rotation |
| NEO-6M GPS | UART | Location |
| SIM800L GSM | Serial | SMS and call |
| DS3231 RTC | I²C | Timekeeping |
| microSD card | Pi card slot | OS and recordings |
| LM2596 buck converter | – | About 4 V for the SIM800L |
| 5 V supply | – | Pi power |
| 12 V LiPo battery | – | Primary source |
 
<div align="center">
<img src="media/circuit-diagram.png" alt="Circuit diagram" width="750">
</div>
 
> [!WARNING]
> Power the SIM800L from the ~4 V regulator output, **not** from 5 V. Connect all grounds together.
 
| Signal | Raspberry Pi |
|---|---|
| MPU6050 and DS3231 SDA | GPIO 2 |
| MPU6050 and DS3231 SCL | GPIO 3 |
| SIM800L NET | GPIO 27 |
| SIM800L RX / TX | GPIO 8 / GPIO 7 |
| NEO-6M TX / RX | Physical pins 8 and 10 |
 
## Validation and test results
 
| Parameter | Design target | Measured |
|---|---|---|
| Detection latency | < 1 s | ~1 s |
| Pre-event footage retained | 10 s | 8–10 s |
| Saved clip length | 30 s | 30 s |
| End-to-end alert latency | < 15 s | ~13 s |
| Positional error | < 5 m | < 7 m (target not met) |
 
## Known limitations
 
- This is a student prototype on a model chassis. It is not certified for use in real vehicles.
- **Encryption is a prototype placeholder.** XOR does not provide real security or tamper protection. AES-256 is the planned replacement.
- The SIM800L works only on 2G networks.

 ## Demonstration
 
> 🎬 **YouTube link space:** demo coming soon.
 
<!-- Replace VIDEO_ID (both places), move these lines out of the comment and delete the line above.
 
<div align="center">
<a href="https://www.youtube.com/watch?v=VIDEO_ID">
<img src="https://img.youtube.com/vi/VIDEO_ID/hqdefault.jpg" alt="Watch the demo on YouTube" width="640">
</a>
</div>
-->
 
## Team
 
| Name | USN |
|---|---|
| Abdul Azeem | 1RR23EC002 |
| Charan R A | 1RR23EC016 |
| Dhiraj Sharma M S | 1RR23EC031 |
| Harsha M | 1RR23EC040 |
 
**Guide:** Dr. Sunitha R, HOD, Dept. of ECE, RajaRajeswari College of Engineering, Bengaluru (VTU), 2025–26
 
