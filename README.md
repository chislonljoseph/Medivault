<div align="center">



<img src="Images/Logo.png" alt="MediVault Logo" width="220"/>



\# 🏥 MediVault



\### Smart Medicine Storage and Reminder System



\*A custom ESP32-based PCB designed using KiCad\*



!\[KiCad](https://img.shields.io/badge/KiCad-10-blue)

!\[ESP32](https://img.shields.io/badge/ESP32-WROOM--32E-red)

!\[PCB](https://img.shields.io/badge/PCB-2\_Layer-green)

!\[Status](https://img.shields.io/badge/Status-Hardware\_Completed-brightgreen)



</div>



\---



\# 📖 Overview



\*\*MediVault\*\* is a custom-designed two-layer PCB developed for a smart medicine storage and reminder system.



The hardware is centered around the \*\*ESP32-WROOM-32E\*\* microcontroller and integrates a Real-Time Clock (RTC), environmental sensing, user interface peripherals, and actuator interfaces to provide a platform for medication reminder and monitoring applications.



This repository contains the complete KiCad project, custom libraries, manufacturing files, and project documentation.



\---



\# 🎯 Project Objectives



\- Design a compact and manufacturable two-layer PCB.

\- Develop a modular hardware platform for a smart medicine management system.

\- Integrate sensing, timing, display, and actuator interfaces.

\- Prepare the design for PCB fabrication and assembly.

\- Maintain professional documentation and version control using Git and GitHub.



\---



\# ✨ Features



\- ESP32-WROOM-32E Microcontroller

\- USB Type-C Power Input

\- DS3231 Real-Time Clock

\- DHT22 Temperature \& Humidity Sensor

\- OLED Display Interface

\- Servo Motor Interface

\- IR Sensor Interface

\- Buzzer Output

\- Push Button Inputs

\- Status LEDs

\- Four M3 Mounting Holes

\- Two-Layer PCB designed using KiCad



\---



\# 🛠 Hardware Overview



| Component | Purpose |

|-----------|---------|

| ESP32-WROOM-32E | Main Controller |

| DS3231 RTC | Timekeeping for medicine reminders |

| DHT22 | Temperature \& humidity monitoring |

| OLED Display | User interface |

| Servo Motor | Medicine compartment actuation |

| IR Sensor | Detection interface |

| Buzzer | Audible reminder alerts |

| Push Buttons | User interaction |

| USB Type-C | Power input |



\---



\# 🧠 System Architecture



```text

&#x20;                   USB Type-C

&#x20;                        │

&#x20;                        ▼

&#x20;              +------------------+

&#x20;              |      ESP32       |

&#x20;              +------------------+

&#x20;                │   │   │   │   │

&#x20;                │   │   │   │   └────► Buzzer

&#x20;                │   │   │   └────────► Servo

&#x20;                │   │   └────────────► OLED Display

&#x20;                │   └────────────────► DHT22

&#x20;                ├────────────────────► DS3231 RTC

&#x20;                └────────────────────► Buttons / IR Sensor

```



\---



\# 📸 Project Gallery



\## PCB Layout



!\[PCB Layout](Images/PCB\_Layout.png)



\---



\## 3D Front View



!\[PCB Front](Images/PCB\_3D\_Front.png)



\---



\## 3D Back View



!\[PCB Back](Images/PCB\_3D\_Back.png)



\---



\## Schematic



!\[Schematic](Images/Schematic.png)



\---



\# ✅ Design Verification



| Verification | Status |

|--------------|--------|

| Electrical Rules Check (ERC) | ✅ Passed |

| Design Rules Check (DRC) | ✅ Passed |

| Copper Fill | ✅ Completed |

| Mounting Holes | ✅ Added |



\### ERC Report



!\[ERC](Images/ERC\_Result.png)



\### DRC Report



!\[DRC](Images/DRC\_Result.png)



\---



\# 📂 Repository Structure



```text

Medivault/

│

├── Hardware/

│   ├── Medivault.kicad\_pro

│   ├── Medivault.kicad\_sch

│   ├── Medivault.kicad\_pcb

│   ├── fp-lib-table

│   └── sym-lib-table

│

├── Libraries/

│   ├── DHT22/

│   └── DS3231SN\_/

│

├── Images/

│

├── Production/

│   ├── Gerber/

│   ├── Drill/

│   ├── BOM.csv

│   └── Pick\_and\_Place.pos

│

├── README.md

└── .gitignore

```



\---



\# 🏭 Manufacturing Files



The \*\*Production\*\* directory contains all files required for PCB fabrication and assembly.



\- Gerber Files

\- Drill Files

\- Bill of Materials (BOM)

\- Pick and Place File



These files are ready for submission to PCB manufacturers such as JLCPCB or PCBWay.



\---



\# 🚀 Future Improvements



\- ESP32 firmware implementation

\- Mobile application integration

\- Wi-Fi notification support

\- Battery backup

\- Compact enclosure design

\- OTA firmware updates



\---



\# 🛠 Software Used



\- KiCad 10

\- Git

\- GitHub



\---



\# 👨‍💻 Author



\*\*Chislon L Joseph\*\*



B.Tech Electronics and Communication Engineering



Cochin University of Science and Technology (CUSAT)



\---



\## ⭐ If you found this project interesting, consider giving it a star!

