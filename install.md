# HIDPi Installation Guide

This guide will help you set up **HIDPi** on your Raspberry Pi 4 or 5 and turn it into a physical USB Mouse & keyboard.

---

## Requirements

- Raspberry Pi which support Raspberry Pi OS(lite or normal - 32 or 64-bit) (I didn't test it on Legacy OS!)
- Internet connection  
- USB-C cable to connect Pi to target computer  

---

## Installation Steps

### 1. Update your system (Optional)
```bash
sudo apt update
```

### 2. Install required libraries
```bash
sudo apt install libusb-1.0-0-dev libudev-dev -y
```

### 3. Download the HIDPi setup script
```bash
curl -L https://raw.githubusercontent.com/MohammadrezaRah/Raspberry-4-5-to-keyboard/Experimental/HIDPi_Setup.py -o HIDPi_Setup.py
```

### 4. Run the HIDPi setup script
```bash
sudo python3 HIDPi_Setup.py
```

> After running, a reboot required. HIDPi will automatically start after boot.

### 5. To Install Library for Python Globally

- [Library Installation for Python](https://github.com/MohammadrezaRah/Raspberry-4-5-to-keyboard/wiki/Library)  

---

# Uninstall HIDPi
```bash
sudo python3 HIDPi_Setup.py uninstall
```

> This command will revert all HIDPi changes.

---

## Additional Resource
- [HIDPi GitHub Repository](https://github.com/MohammadrezaRah/Raspberry-4-5-to-keyboard)  

---

## Notes

- HIDPi is designed for Raspberry Pi 4 and 5.  
- The script must be run with **root privileges**.  
- After installation, your device will be recognized as a **USB HID (keyboard and mouse)**.
