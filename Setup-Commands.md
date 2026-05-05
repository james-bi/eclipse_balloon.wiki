# 🚀 Sixfab 4G HAT: New Unit Initialization Guide

Este documento contiene los pasos necesarios para configurar un nuevo Sixfab 3G-4G LTE Base HAT cuando se empareja con una Raspberry Pi (basado en una imagen clonada de Ubuntu).

### Requisitos Previos
*   Tarjeta SD clonada con `NetworkManager` y `minicom` instalados.
*   Tarjeta SIM de Sixfab insertada.
*   Puente (Bridge) o cable Micro-USB de datos conectado al puerto **USB (OTG)** de la Pi Zero (el puerto central).

---

## 1. Encendido del Hardware (Wake Up)
Los HATs nuevos suelen venir apagados. Es necesario enviar un pulso al pin **GPIO 22** para que la Pi detecte el módem por el bus USB.

```bash
# Configurar el pin como salida
sudo pinctrl set 22 op

# Pulso High (Encender) -> Low (Mantener)
sudo pinctrl set 22 dh
sleep 2
sudo pinctrl set 22 dl

# Esperar 10 segundos a que el bus USB registre el dispositivo
sleep 10
lsusb