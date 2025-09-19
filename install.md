# Installation Guide

This guide will help you set up HIDPi on your Raspberry Pi 4/5 and turn it into a physical USB keyboard.

---

## Requirements

- Raspberry Pi 4 or 5
- Raspberry Pi OS Lite
- Internet connection
- USB-C cable to connect Pi to target computer

---

## Copy Commands Below to Your RaspberryPi Terminal

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install libusb-1.0-0-dev libudev-dev -y
curl https://raw.githubusercontent.com/MohammadrezaRah/Raspberry-4-5-to-keyboard/refs/heads/Experimental/HIDPi_Setup.py -o HIDPi_Setup.py
sudo python3 HIDPi_Setup.py

---
[to Install Library for Python](https://github.com/MohammadrezaRah/Raspberry-4-5-to-keyboard/wiki/Library)
