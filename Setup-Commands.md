Bhai James, here is the full, "all-in-one" comprehensive wiki page. It combines our troubleshooting wins, the hardware quirks of the sticker antenna, and the critical airborne configuration into one clean document. 

*** 

# 🛰️ Sixfab 4G HAT: Comprehensive GPS & Telemetry Guide 

This document provides the complete setup and operational procedures for using the **Quectel EC25 modem** on a Raspberry Pi for high-altitude ballooning. 

--- 

## 🛠 1. Permanent System Configuration (One-Time) 

Run these commands once during the initial build of the Raspberry Pi image. 

### Install Required Utilities 
`socat` is the primary tool for communicating with the modem's AT command interface without locking the terminal. 
```bash 
sudo apt update && sudo apt install socat -y 
``` 

### Enable ECM (Ethernet) Mode 
The modem must be in ECM mode to allow simultaneous 4G internet data and AT command access (for GPS). 

1. Connect to the modem: `sudo minicom -D /dev/ttyUSB2` 
2. Run: `AT+QCFG="usbnet",1` 
3. Run: `AT+CFUN=1,1` 
4. The modem will reboot. You should now see a `usb0` interface in `ifconfig`. 

--- 

## 🚀 2. Pre-Flight Initialization (Every Launch) 

Because the modem loses its internal clock and satellite almanac when powered off, this sequence **must** be run every time the Pi boots to ensure a fast GPS lock. 

### Step A: Power on the HAT 
If the modem isn't responding, pulse the power pin (GPIO 22). 
```bash 
sudo pinctrl set 22 op 
sudo pinctrl set 22 dh 
sleep 2 
sudo pinctrl set 22 dl 
sleep 10 
``` 

### Step B: Sync Clock & Assisted GPS (A-GPS) 
GPS satellites require precise time synchronization. Since we have a 4G connection, we bypass the 12-minute satellite download by pulling time and orbits from the internet. 
```bash 
# 1. Enable GPS Engine 
echo 'AT+QGPS=1' | sudo socat - /dev/ttyUSB2,crnl 

# 2. Sync Modem Clock to 2026 (via 4G) 
echo 'AT+QNTP=1,"pool.ntp.org"' | sudo socat - /dev/ttyUSB2,crnl 

# 3. Inject XTRA Satellite Almanac 
echo 'AT+QGPSXTRA=1' | sudo socat - /dev/ttyUSB2,crnl 
echo 'AT+QGPSXTRADATA=1' | sudo socat - /dev/ttyUSB2,crnl 
``` 

### Step C: Enable Airborne Mode (Critical) 
Standard GPS modules often lock out above 12,000m or at high velocities. This command tells the modem it is on a flight platform. 

```bash 
# Set Dynamic Model to 'Airborne < 1g' 
echo 'AT+QGPSCFG="dynamicmodel",6' | sudo socat - /dev/ttyUSB2,crnl 
``` 

--- 

## 📊 3. Live Monitoring & Diagnostics 

### Test 4G Connectivity 
Ensure the data pipe is open using the cellular interface specifically. 
```bash 
ping -I usb0 -c 4 8.8.8.8 
``` 

### Monitor Satellite Signal Strength (NMEA Stream) 
Use this to check how many satellites are in view and their **SNR** (Signal-to-Noise Ratio). 
```bash 
# Watch for numbers in the $GPGSV lines. SNR > 25 is required for a lock. 
sudo timeout 10s cat /dev/ttyUSB1 
``` 

### Retrieve Telemetry String 
Once a "3D Fix" is achieved, this command returns the mission-critical data. 

```bash 
echo 'AT+QGPSLOC=2' | sudo socat - /dev/ttyUSB2,crnl 
``` 

**Data Format:** `Time, Latitude, Longitude, HDOP, Altitude, Fix, Course, Speed, Date, Satellites` 

--- 

## ⚠️ 4. Hardware & Troubleshooting Tips 

### Sticker Antenna Optimization 
* **Orientation:** The gold/ceramic side of the sticker **must** face the open sky. 
* **Ground Plane:** Performance increases significantly if the sticker is attached to a small piece of aluminum foil (approx. 5cm x 5cm). 
* **Indoors:** You will likely see `+CME ERROR: 516` (No Fix) while indoors. The sticker antenna usually requires a 180° unobstructed view of the sky. 

### Common Error Codes 

| Error | Meaning | Fix | 
| :--- | :--- | :--- | 
| **504** | Session Already Active | GPS is already powered on. | 
| **516** | Not Fixed | Antenna needs more time or better sky view. | 
| **509** | Time Not Synced | Re-run the `AT+QNTP` command. | 
| **Noise** | `AT+Q / ERROR` | Ignore. This is serial "chatter" between the Pi and Modem. | 

--- 

### 🗂️ Soria Mission Context 
* **Ground Altitude:** ~650m MSL. 
* **Mission Goal:** Use 4G telemetry to track the payload in real-time until the 18,000m threshold or cellular tower fade. 
* **Scripting:** It is recommended to wrap the **Pre-Flight Initialization** into a Python startup script (`@reboot`) to ensure the payload is autonomous.