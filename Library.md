# Installation Guide

This guide will help you set up HIDPi on your Raspberry Pi 4/5 and turn it into a physical USB keyboard.

---

## Copy Commands Below to Your RaspberryPi Terminal

```bash
sudo apt install git python3-pip -y
git clone https://github.com/MohammadrezaRah/Raspberry-4-5-to-keyboard.git
cd Raspberry-4-5-to-keyboard/library
pip install . --break-system-packages # it won't overwrite anything so it shouldn't do any harm


