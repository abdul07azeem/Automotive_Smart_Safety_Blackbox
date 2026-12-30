<div align="center">

# 🚗 Automotive Smart Safety Black Box

**Detects a crash, preserves the video, and calls for help on its own.**

![Platform](https://img.shields.io/badge/platform-Raspberry%20Pi%20Zero%202%20W-c51a4a)
![Language](https://img.shields.io/badge/language-Python%203-3776ab)
![Status](https://img.shields.io/badge/status-prototype-orange)
![Award](https://img.shields.io/badge/TEXPLORE%202025-1st%20place-gold)

[▶ Demo](#demo-video) · [How it works](#how-it-works) · [Hardware](#hardware) · [Quick start](#quick-start) · [Results](#test-results) · [Docs](#documentation)

<img src="docs/images/prototype.png" alt="Prototype on a model chassis" width="800">

</div>

---

## Table of contents

- [Overview](#overview)
- [Demo video](#demo-video)
- [Features](#features)
- [How it works](#how-it-works)
- [Hardware](#hardware)
- [Quick start](#quick-start)
- [Test results](#test-results)
- [Documentation](#documentation)
- [Repository structure](#repository-structure)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [FAQ](#faq)
- [Team](#team)
- [References](#references)

## Overview

After a road accident, help can be delayed and there is often no reliable record of what happened. This black box addresses both: it watches the vehicle continuously, and when it detects an impact it preserves the video, records the location and alerts an emergency contact without any action from the driver.

> 📷 **Image space:** Project banner or team photo

<!-- Add the file, then move this line out of the comment:
![Project banner or team photo](docs/images/banner.jpg)
-->

## Demo video

> 🎬 **YouTube link space:** demo coming soon.

<!-- Replace VIDEO_ID (both places) with the part after "v=" in your YouTube link,
     move these lines out of the comment and delete the "link space" line above.

<div align="center">
<a href="https://www.youtube.com/watch?v=VIDEO_ID">
<img src="https://img.youtube.com/vi/VIDEO_ID/hqdefault.jpg" alt="Watch the demo on YouTube" width="640">
</a>
<p><b>▶ Click the image to watch the demo</b></p>
</div>
-->

## Features

| | Feature | What it does |
|---|---|---|
| 💥 | Crash detection | Watches for acceleration spikes on the MPU6050 |
| 🎥 | Pre-crash video | Keeps the last few seconds in a circular buffer |
| 📍 | Location | Reads coordinates from the NEO-6M GPS |
| 📞 | Emergency alert | Calls a contact and sends an SMS with a map link |
| 🔒 | Encrypted file | Saves the clip as a `.bin` file (XOR placeholder, see [Limitations](#limitations)) |

## How it works

The system has two states: **monitoring** (normal driving) and **emergency** (after an impact).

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
![Block diagram](docs/images/block-diagram.png)
-->

### 1. Power-up and initialisation

The 12 V battery feeds the LM2596 buck converter, which supplies about 4 V to the GSM module. The Pi runs from a separate 5 V supply. The program then starts the camera and sensors and waits for them to be ready.

> 📷 **Image space:** Powered-up hardware

<!-- Add the file, then move this line out of the comment:
![Powered-up hardware](docs/images/power-up.jpg)
-->

### 2. Monitoring and the circular buffer

While driving, the camera records into a **circular buffer**: a fixed-size store that holds only the latest few seconds. New footage overwrites the oldest, so the buffer never grows.

```
time ------------------------------------------->
[old, overwritten] [ last ~10 s held in buffer ] <- live camera
```

This means the moments *before* a crash are already captured when the crash happens, and ordinary driving does not fill the microSD card.

> 📷 **Image space:** Circular buffer illustration

<!-- Add the file, then move this line out of the comment:
![Circular buffer illustration](docs/images/circular-buffer.png)
-->

### 3. Crash detection

The MPU6050 is read over I²C. It provides acceleration and rotation on three axes each. A sudden spike in acceleration beyond the set threshold is treated as a crash, and the system switches to emergency mode. The measured detection delay was about 1 second.

The threshold matters: set too low, potholes and hard braking cause false alarms; set too high, real impacts are missed.

> 📷 **Image space:** MPU6050 readings during a test impact

<!-- Add the file, then move this line out of the comment:
![MPU6050 readings during a test impact](docs/images/crash-detection.png)
-->

### 4. Evidence capture

On a trigger, the buffered pre-crash footage (8–10 s measured) is kept, and recording continues so that the aftermath is included. The saved clip is 30 s long in total.

> 📷 **Image space:** Frame from a recorded test clip

<!-- Add the file, then move this line out of the comment:
![Frame from a recorded test clip](docs/images/recorded-frame.jpg)
-->

### 5. Location and emergency alert

The NEO-6M sends position data to the Pi over a serial (UART) link. The Pi then commands the SIM800L, also over a serial link, to call the emergency contact and send an SMS like this:

```
ACCIDENT ALERT !!
A crash has been detected.
Location: <latitude>, <longitude>
Google Maps: https://maps.google.com/?q=<latitude>,<longitude>
Please send help immediately.
```

The call draws attention at once, and the message gives responders a map link. The alert took about 13 seconds from the crash.

> 📷 **Image space:** SMS and incoming call on the phone (blur phone numbers)

<!-- Add the file, then move this line out of the comment:
![SMS and incoming call on the phone (blur phone numbers)](docs/images/alert.jpg)
-->

### 6. Encryption and storage

After recording finishes, the video is encrypted and written to `encrypted_video.bin`, so it cannot be opened directly in a media player.

> 📷 **Image space:** Console output of a full crash run

<!-- Add the file, then move this line out of the comment:
![Console output of a full crash run](docs/images/console-output.png)
-->

### 7. Decryption

An authorised user applies the key to recover the video. XOR is symmetric, so the same operation and key both encrypt and decrypt:

```
original  XOR key = encrypted
encrypted XOR key = original
```

> 📷 **Image space:** Encrypted file and recovered video

<!-- Add the file, then move this line out of the comment:
![Encrypted file and recovered video](docs/images/decryption.png)
-->

### Crash event sequence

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

## Hardware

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
<img src="docs/images/circuit-diagram.png" alt="Circuit diagram" width="750">
</div>

> [!WARNING]
> Power the SIM800L from the ~4 V regulator output, **not** from 5 V. Connect all grounds together.

Pin connections, power notes and the I²C address setting are in the [hardware guide](docs/HARDWARE.md).

## Quick start

```bash
git clone <repo-url>
cd <repo-folder>
sudo apt install python3-picamera2 i2c-tools
pip install -r requirements.txt --break-system-packages
sudo python3 src/Blackbox.py
```

Enable I²C and the serial port and set your emergency contact first. Follow the [setup guide](docs/SETUP.md) for each step.

## Test results

| Test | Target | Measured |
|---|---|---|
| Crash detection delay | < 1 s | ~1 s |
| Pre-crash video retained | 10 s | 8–10 s |
| Saved clip length | 30 s | 30 s |
| Time to SMS and call | < 15 s | ~13 s |
| GPS location error | < 5 m | < 7 m (target not met) |

<details>
<summary><b>What each measurement means</b></summary>

- **Detection delay:** from the MPU6050 spike to the Pi reacting.
- **Pre-crash video:** footage from before the impact that survives in the clip.
- **Time to SMS and call:** from the crash to the alert going out.
- **GPS error:** distance between the true position and the logged coordinates.

</details>

## Documentation

| Guide | Contents |
|---|---|
| [Hardware](docs/HARDWARE.md) | Pin map, power design, I²C addresses |
| [Setup](docs/SETUP.md) | OS configuration and checking each module |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Common faults and fixes |

## Repository structure

```
.
├── README.md
├── requirements.txt
├── .gitignore
├── src/
│   ├── Blackbox.py          # main program
│   └── decrypt.py           # recovers the saved video
└── docs/
    ├── HARDWARE.md
    ├── SETUP.md
    ├── TROUBLESHOOTING.md
    └── images/
```

## Limitations

- This is a student prototype on a model chassis. It is not certified for use in real vehicles.
- **Encryption is a prototype placeholder.** It uses a simple XOR operation, which does not provide real security or tamper protection. AES-256 is the planned replacement.

## Roadmap

- [x] Crash detection with MPU6050
- [x] Pre-crash buffering
- [x] GPS location in SMS, plus phone call
- [x] Prototype encryption (XOR)
- [ ] AES-256 encryption with proper key management
- [ ] Over-speeding, harsh braking and sharp turn detection
- [ ] Cloud upload and fleet dashboard
- [ ] Theft detection alerts
- [ ] Vehicle diagnostics

## FAQ

<details>
<summary><b>Why record into a buffer instead of saving everything?</b></summary>

It keeps the moments before a crash without filling the card during normal driving.
</details>

<details>
<summary><b>Does it need the internet?</b></summary>

No. Alerts go over the GSM network as a call and SMS. It does need 2G coverage, because the SIM800L is a 2G module.
</details>

<details>
<summary><b>Can it be fitted to a real vehicle?</b></summary>

Not yet. It is a prototype and needs an enclosure, automotive-grade power protection and real-world testing.
</details>

## Team

| Name | USN |
|---|---|
| Abdul Azeem | 1RR23EC002 |
| Charan R A | 1RR23EC016 |
| Dhiraj Sharma M S | 1RR23EC031 |
| Harsha M | 1RR23EC040 |

**Guide:** Dr. Sunitha R, HOD, Dept. of ECE, RajaRajeswari College of Engineering, Bengaluru (VTU), 2025–26

## References

1. Charana P. L. et al., *Car Black Box System for Accident Analysis using IoT*, ICDCOT, IEEE, 2024.
2. M. Bhawkar et al., *Car Accident Alerting System*, IRJMETS, vol. 7, issue 3, 2025.
3. P. N. Sutar et al., *Vehicle Black Box and Security System using Microcontroller*, IRJMETS, vol. 5, issue 11, 2023.
4. Sasi Rekha P. et al., *Intelligent Vehicle Black Box System Using IoT*, E3S Web of Conferences (ICONNECT), 2023.

---

<div align="center">

⭐ If this project helped you, consider starring the repository.

</div>
