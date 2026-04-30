# Autonomous-Pipeline-Inspection-Robot-with-Motion-Coupled-Energy-Harvesting
# 4WD Autonomous Robot with Piezoelectric Energy Harvesting

## 🛠 System Architecture
This robot is split into three primary subsystems:
1. **Drive System**: 4WD controlled via ESP32 over a Web Interface.
2. **Vision System**: Live streaming via ESP32-CAM in Access Point mode.
3. **Energy System**: Harvesting mechanical energy using piezoelectric discs to charge a secondary battery.

## ⚡ Energy Harvesting Circuit
As shown in `hardware/piezo_energy_harvesting.jpg`, the system uses:
- **Piezo Discs**: To capture vibrations.
- **Bridge Rectifier**: To convert AC to DC.
- **MT3608 Booster**: To step up voltage for the TP4056 charging module.

## 🕹 How to Use
1. **Movement**: Connect to the ESP32 WiFi and navigate to the Local IP to use the web-based directional buttons.
2. **Camera**: Connect to the `Robot-Cam` WiFi hotspot and visit `http://192.168.4.1` for the live feed.

## 📸 Circuit Diagrams
Refer to the `/hardware` folder for full schematics of the motor drive and camera connections.
