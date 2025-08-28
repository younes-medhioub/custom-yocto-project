# Techleef Yocto Training Project

This project is an **open community initiative by Techleef** aimed at learning, practicing, and mastering the Yocto Project ecosystem.  
It provides a hands-on setup for building and customizing embedded Linux distributions while following best practices.

---

## 📌 Project Goals
- Gain practical experience with **Yocto Project**.
- Build a **custom Linux distribution** from scratch.
- Learn how to manage **layers, recipes, and dependencies**.
- Automate builds for reproducibility and collaboration.

---

## ✅ Work Completed
- **Created `meta-techleef` layer**  
  Includes runtime dependencies developed in earlier work.
- **Integrated via GitHub**  
  Fetched and added the `meta-techleef` layer from a GitHub repository.
- **Custom Distro Layer**  
  Configured a distribution layer `meta-techleef-distro` based on `poky` with custom settings.
- **Automated Builds with KAS**  
  Simplified build setup and reproducibility using [kas](https://kas.readthedocs.io/).

---

## 🚀 Getting Started
### Prerequisites
- Linux host machine (Ubuntu/Debian recommended).
- Required Yocto dependencies installed:  
  ```bash
  sudo apt-get install gawk wget git diffstat unzip texinfo gcc build-essential \
  chrpath socat cpio python3 python3-pip python3-pexpect xz-utils debianutils \
  iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev \
  pylint3 xterm

