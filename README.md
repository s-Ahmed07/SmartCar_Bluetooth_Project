# 🚗 Smart Car Bluetooth Project

### 👨‍💻 Developed by: **Salah Ahmed**  
**Arab Academy for Science, Technology & Maritime Transport (AASTMT)**  

---

## 🧠 Project Overview
This project is a **fully-featured Arduino-based smart car**, designed for manual and automatic navigation using Bluetooth and sensor feedback.  
It combines **electronics, mechanics, and embedded software** in a single system.

---

## ⚙️ Features
✅ Dual motor drive via **L298N Motor Driver**  
✅ Steering via **Servo Motor**  
✅ **Ultrasonic & IR sensors** for obstacle detection  
✅ **Automatic reverse and smart braking**  
✅ **Multi-speed control** (25%–50%–75%–100%)  
✅ **Relay-controlled headlight system**  
✅ **BMW-style horn sound + reverse alarm**  
✅ **Real-time distance and battery level on LCD**  
✅ **Bluetooth control via MIT App Inventor app**  
✅ **Structured code design (C++ modules)**

---

## 🧩 System Components
| Component | Description |
|------------|-------------|
| Arduino UNO | Main controller |
| L298N | Dual DC motor driver |
| HC-05 | Bluetooth communication |
| Relay module | Controls LED headlights |
| Buzzer | Horn + reverse alarm |
| 2x Geared Motors | Rear wheel drive |
| 2x Front Wheels | Controlled via servo |
| Ultrasonic Sensor (HC-SR04) | Distance measurement |
| IR Sensor | Edge/obstacle detection |
| Servo Motor (2x) | Steering + Ultrasonic rotation |
| LCD (16x2 I2C) | Display system status |
| Voltage Divider | Battery voltage measurement |

---

## 🧮 Circuit Overview
Main wiring summary (Arduino UNO pins):
| Module | Pin | Function |
|---------|-----|----------|
| L298N IN1–IN4 | 4–7 | Motor control |
| L298N ENA–ENB | 9–10 | PWM speed control |
| Servo (Steering) | 8 | Front wheel steering |
| Servo (Ultrasonic) | 13 | Sensor rotation |
| Ultrasonic | TRIG=A1, ECHO=A2 | Distance sensing |
| Relay | 12 | Headlights control |
| Buzzer | 11 | Horn/alarm |
| IR Sensor | A0 | Obstacle detection |
| Voltage Divider | A3 | Battery reading |
| HC-05 Bluetooth | RX=2, TX=3 | Communication |
| LCD I2C | SDA=A4, SCL=A5 | Display |

---

## 📱 MIT App Inventor Interface
The project can be controlled via a **custom Android app** built in [MIT App Inventor](https://appinventor.mit.edu/).

### Controls:
| Action | Command |
|---------|----------|
| Forward | F |
| Backward | B |
| Left | L |
| Right | R |
| Stop | S |
| Headlights ON/OFF | W / w |
| Horn | H |
| Change Horn Type | K |
| Auto Mode | A |
| Manual Mode | M |
| Speed Levels | 1–4 |

### App Features:
- Buttons for movement & horn  
- Slider for speed (1–4)  
- Real-time display of distance and battery level  
- Color change alert when obstacle <10cm  

---

## 🔋 Voltage Divider (Battery Measurement)
Used to safely measure battery voltage (e.g. 12V) on Arduino’s 5V analog input.

Example values:
Formula:

---

## 💡 How to Run
1. Upload the `SmartCar.ino` code to Arduino UNO.  
2. Connect all components as listed above.  
3. Pair your phone with `HC-05` (PIN: 1234).  
4. Open the MIT App Inventor app and connect.  
5. Control car via Bluetooth commands or switch to Auto mode.

---

## 📂 Project Structure

---

## 🏆 Future Enhancements
- Add line-following mode  
- Integrate voice control commands  
- Add obstacle mapping with memory  
- Display advanced telemetry in app  

---

## 📸 Gallery (optional)
Add your project images here once assembly is complete:

---

## 🧑‍🔧 Author
**Salah Ahmed**  
Department of Marine Engineering, AASTMT  
📧 salahahmedsa2801@gmail.com
---

## 📸 Project Images & 3D View

| Components Overview | 3D Top View | Final Assembly |
|----------------------|-------------|----------------|
| ![Arduino + Modules](media/arduino_components.jpg) | ![Top View 3D](media/smartcar_topview_3d.jpg) | ![Final Car](media/smartcar_final_assembly.jpg) |

> The images show the complete setup of the Smart Car including Arduino UNO, L298N motor driver, HC-05 Bluetooth module, ultrasonic sensor on servo, LCD display, and dual geared motors mounted on the chassis.

---


---

### ⭐ If you like this project, don’t forget to give it a star on GitHub!

