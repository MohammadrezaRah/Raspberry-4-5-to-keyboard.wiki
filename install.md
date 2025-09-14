# Installation

This guide will help you set up HIDPi on your Raspberry Pi 4/5.

## Requirements

- Raspberry Pi 4 or 5
- Raspberry Pi OS Lite
- Internet connection

## Installation Steps

1. Update packages:

```bash
sudo apt update
sudo apt upgrade -y
Install dependencies:

bash
Copy code
sudo apt install libusb-1.0-0-dev libudev-dev -y
Download setup script:

bash
Copy code
curl https://github.com/YOURUSERNAME/YOURREPO/raw/main/HIDPi_Setup.py -o HIDPi_Setup.py
Run setup:

bash
Copy code
sudo python3 HIDPi_Setup.py
Clean up:

bash
Copy code
rm HIDPi_Setup.py
Notes
Only use on your own Raspberry Pi.

Follow instructions carefully.