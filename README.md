# ESP32-OLED-Animation
Real-time bitmap animation rendering on 128x64 SPI OLED displays using ESP32.
# ESP32 OLED Animation Engine

A lightweight ESP32-based OLED animation engine capable of rendering bitmap video frames on SPI SSD1306 displays in real time.

---

# Features

* Real-time OLED bitmap animation
* SPI SSD1306 support
* ESP32 optimized rendering
* Frame-by-frame animation playback
* PlatformIO compatible
* Custom GIF/video conversion support

---

# Hardware Used

* ESP32 Dev Module
* 128x64 SSD1306 SPI OLED Display

---

# OLED Connections

| OLED Pin   | ESP32 Pin |
| ---------- | --------- |
| VCC        | 3.3V      |
| GND        | GND       |
| SCK        | GPIO18    |
| SDA / MOSI | GPIO23    |
| DC         | GPIO13    |
| CS         | GPIO14    |
| RES        | GPIO4     |

---

# Libraries Used

* Adafruit GFX Library
* Adafruit SSD1306

---

# Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/esp32-oled-animation-engine.git
```

Open using VS Code + PlatformIO.

Build and upload:

```bash
pio run --target upload
```

---

# Project Structure

```text
src/
 └── main.cpp

platformio.ini
README.md
```

---

# Animation Workflow

```text
Video/GIF
   ↓
Frame Extraction
   ↓
Resize to 64x64
   ↓
Bitmap Conversion
   ↓
ESP32 OLED Playback
```

---

# Future Improvements

* SD card video playback
* Better frame compression
* Audio synchronization
* Multi-animation support
* Game-style UI engine

---

# Demo

Will be uploaded soon

---

# License

MIT License
