# 🚀 Sixfab 4G HAT: New Unit Initialization Guide

This document covers the one-time setup required when a brand-new Sixfab 3G-4G LTE Base HAT is paired with a Raspberry Pi using a cloned Ubuntu SD card image.

### Prerequisites
*   Cloned SD card with `NetworkManager` and `minicom` pre-installed.
*   Sixfab SIM card inserted.
*   Micro-USB Data Bridge or Cable connected to the **USB (OTG)** port of the Pi Zero (the middle port).

---

## 1. Physical Power-Up (Wake Up)
New HATs are often shipped in a "Power Off" state. You must pulse **GPIO 22** to wake the modem so the Pi can detect it on the USB bus.

```bash
# Set the pin as an output
sudo pinctrl set 22 op

# Pulse High (Power On) then Low (Hold)
sudo pinctrl set 22 dh
sleep 2
sudo pinctrl set 22 dl

# Wait 10 seconds for the USB bus to register the modem
sleep 10
lsusb