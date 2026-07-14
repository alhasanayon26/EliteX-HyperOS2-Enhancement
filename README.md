# HyperOS 2 Elite Enhancer

A comprehensive all-in-one systemless enhancement module designed exclusively for **HyperOS 2 (Android 15)**. Fully compatible with **Magisk**, **KernelSU**, and **KernelSU Next**, this module combines multiple premium features, hidden system enhancements, and performance optimizations into a single package, delivering a flagship-like HyperOS experience on supported Xiaomi, Redmi, and POCO devices.

From unlocking premium interface elements and high-end features to enabling Google Mobile Services on Chinese ROMs, this module is built to enhance both functionality and aesthetics while maintaining excellent stability and performance.

---

## Features

- 🌐 Enables **Google Mobile Services (GMS)** on supported Chinese ROMs
- 📱 Xiaomi EU-style **About Device** specifications
- 🎨 HyperOS 3 themed **About Device** interface
- ⚡ Unlocks hidden **Performance Mode**
- ✨ Enables premium high-end HyperOS features
- 🌫️ Lite Blur Control Center with smooth animations
- 🔋 Extended Power Menu for HyperOS 2
- 🎭 Always-On Display (AOD) linkage animation
- 📺 Unlocks **90Hz Refresh Rate**
- 🛡️ Root hiding through **Zygisk**
- 🚀 Additional HyperOS performance optimizations and system tweaks
- 🔒 Fully compatible with **Magisk**, **KernelSU**, and **KernelSU Next**
- ♻️ Systemless installation with easy removal

---

## Requirements

- HyperOS 2
- Android 15
- Root access
- **Magisk**, **KernelSU**, or **KernelSU Next**

> **⚠️ Compatibility:** This module is designed **only for HyperOS 2 running Android 15. Do NOT install it on HyperOS 3 or other Android versions.**

---

## Important

> **⚠️ Do NOT flash this module directly if you want accurate Xiaomi EU-style device specifications.**

The included `device_info.json` contains default specifications for:

- Redmi Note 13 5G (China)
- POCO X6 Neo 5G

To display your own device specifications, you must edit the configuration file before installation.

---

## Configuration Guide

### Step 1

Download the latest release and extract the ZIP using a file manager such as:

- MiXplorer
- MT Manager

### Step 2

Navigate to:

```text
/system/product/etc/
```

Locate:

```text
device_info.json
```

### Step 3

Open `device_info.json`.

You'll find something similar to:

```json
{
  "basic": {
    "CPU": "",
    "Battery": "",
    "Camera": "",
    "Screen": "",
    "Resolution": ""
  },
  "camera": {
    "front_camera": "",
    "rear_camera": ""
  }
}
```

### Step 4

Fill each empty field with your own device specifications.

Example:

```json
{
  "basic": {
    "CPU": "Snapdragon 8 Elite",
    "Battery": "6000mAh",
    "Camera": "50MP + 50MP + 50MP",
    "Screen": "6.78-inch AMOLED",
    "Resolution": "3200 × 1440"
  },
  "camera": {
    "front_camera": "32MP",
    "rear_camera": "50MP + 50MP + 50MP"
  }
}
```

### Step 5

Save the modified file.

### Step 6

Repack all extracted files into a ZIP archive while preserving the original folder structure.

### Step 7

Flash the newly created ZIP using:

- Magisk
- KernelSU
- KernelSU Next

### Step 8

Reboot your device.

---

## Disclaimer

This module is provided **as-is** without any warranty. Flashing root modules and modifying system components always carries some level of risk. You are solely responsible for any bootloops, data loss, or device issues resulting from the installation or use of this module. Always create a complete backup before making system modifications.

---

## Credits

Xiaomi EU-style About Device specifications are based on the original work by **Harsh10R**.

---

## License

Please respect the original author's work and any applicable licenses associated with third-party components included in this project.
