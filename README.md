# AMK_CYD_Universal_TFT

[![Arduino Compatible](https://img.shields.io/badge/Arduino-Compatible-00979C.svg?style=flat-square&logo=arduino)](https://www.arduino.cc/)
[![Release](https://img.shields.io/badge/Release-v1.8.3-blue.svg?style=flat-square)](https://github.com/aungmoekhine/AMK_CYD_Universal_TFT/releases)
[![ESP32 Core](https://img.shields.io/badge/ESP32-v2.x%20%7C%20v3.x-E7352C.svg?style=flat-square&logo=espressif)](https://github.com/espressif/arduino-esp32)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Hardware](https://img.shields.io/badge/CYD%20%2B%20S3%20RGB-2.4%22%20to%207.0%22-brightgreen.svg?style=flat-square)](https://github.com/aungmoekhine/AMK_CYD_Universal_TFT)

**Universal standalone TFT, touch, sprite, and visual GUI driver for the entire ESP32 Cheap Yellow Display (CYD) family (resistive & capacitive) and ESP32-S3 Parallel RGB displays.**

Zero configuration required. No editing User_Setup.h, no hunting down obscure pinouts, and no recompiling for different screen variants. Works out of the box on **2.4", 2.8", 3.2", 3.5", and 4.0"** CYD resistive and capacitive touch boards with runtime auto-detection, as well as **4.3", 5.0", and 7.0"** ESP32-S3 parallel RGB displays with GT911 capacitive multi-touch.

---

## ⚡ Why AMK_CYD_Universal_TFT?

The popular **ESP32 Cheap Yellow Display (CYD)** boards are incredible value for IoT dashboards and maker projects, but getting them working with standard libraries like TFT_eSPI is notoriously frustrating:
* CYD boards ship with **multiple display controllers** (ILI9341, ST7789, ST7796).
* They use **different screen resolutions** (240x320 vs 320x480).
* Backlight wiring differs across revisions (**GPIO21** on 2.8" vs **GPIO27** on 2.4", 3.2", 3.5", 4.0").
* Color polarities differ (3.2" ST7789 requires inversion, but 2.4" ST7789 does not).
* The **XPT2046 touch controller** is wired completely differently:
  * 2.8" boards wire touch to dedicated bit-bang pins.
  * 2.4", 3.2", 3.5", & 4.0" boards wire touch to the shared HSPI display bus.
  * 2.4" boards have X/Y ADC channels physically swapped.
* Onboard RGB LED pins change between revisions (**GPIO4** vs **GPIO22** for Red; **GPIO16/17** swapped on 024 and 035 models).
* Standard TFT_eSPI requires manually modifying files inside the Arduino `libraries/` directory every single time you change boards.

**AMK_CYD_Universal_TFT solves all of this automatically at runtime.**

---

## 🚀 Key Features

* 🧩 **Expanded Verified (Measured) Hardware Profiles Database [NEW in v1.8.3]**:
  * Added **6 hardware-verified (`measured`) board profiles** to `AMK_Hardware_Profiles.h` without altering any existing verified color tables or MADCTL mappings:
    * **LCDWIKI E32R28T (2.8" ESP32-32E, ILI9341V, XPT2046)**
    * **LCDWIKI E32R35T (3.5" ESP32-32E, ST7796, XPT2046)**
    * **Elecrow CrowPanel 1.28" Round (ESP32-C3, GC9A01 240x240, CST816S + PI4IOE5V6408)**
    * **Freenove FNK0104N (3.5" ESP32-S3, ST77922 QSPI, I2C touch)**
    * **Guition JC3248W535 (3.5" ESP32-S3, AXS15231B QSPI + I2C touch)**
    * **Elecrow CrowPanel 7.0" DIS08070H (ESP32-S3, ST7262 RGB 800x480, GT911)**

* 🛡️ **ESP-IDF 6.0 (Arduino Core 4.0.0) Compatibility, Custom Setup Fix & CI Verification [NEW in v1.8.2]**:
  * **ESP-IDF 6.0 / Arduino Core 4.0.0 Ready**: Updated `chipguy_S3_RGB_display` for ESP-IDF 6.0 (`in_color_format` / `out_color_format`, `dma_burst_size`, and explicit `gpio_num_t` pin casts).
  * **Custom Hardware Setup Guard Fix**: Fixed `AMK_CUSTOM_SETUP_ACTIVE` preprocessor guard in `chipguy_CYD_resistive_display.h` so `AMK_User_Setup.h` custom pinouts compile cleanly.
  * **S3 RGB Demo & Automated CI**: Added `#define AMK_USE_RGB_PANEL` to `ESP32_S3_RGB_Touch_Demo.ino` and added a GitHub Actions workflow (`.github/workflows/compile.yml`) verifying all 19 CYD and ESP32-S3 examples.

* ⚡ **Decoupled Architecture, Text Boundary Protection & VIEWE S3 Capacitive Touch Support [NEW in v1.8.1]**:
  * **Ultra-Fast Decoupled Compilation**: Split into clean `.h` header and `.cpp` implementation, reducing compilation times and eliminating inline bloat.
  * **Text Edge Memory Protection**: Safe boundary clipping in `_drawChar()` completely prevents memory corruption and crashes when rendering text exceeding screen limits.
  * **VIEWE UEDX24320028E 2.8" ESP32-S3 Support**: Auto-detects VIEWE ST7789 IPS SPI panel and CHSC6540 capacitive touch controller on I2C (SDA 1, SCL 3).
  * **Standard Arduino Touch Helper Aliases**: Direct support for `touch.touched()` and `touch.getXY(x, y)` for drop-in compatibility with standard Arduino and TFT_eSPI sketches.
  * **Clean Categorized Examples**: Reorganized into `01_Basics` through `06_Raster_and_Platform_Specific`.

* ⚡ **80 MHz SPI Stress Testing & Direct Unbuffered Raster Animation [NEW in v1.8.0]**:
  * **Certified 80 MHz Bus Testing (`tft.stressTest()`)**: Stress tests SPI transmission with random pixel noise, serial UART traffic, and LED PWM spikes, saving certified speed results to NVS flash (`tft.saveSpeedTest()`).
  * **Direct Unbuffered Raster Animation**: Overcomes classic ESP32 SRAM limitations (no full 150 KB framebuffer needed) by streaming 16-row DMA bounce buffers (7.5 KB - 10 KB) directly to the panel.
  * **Tear-Free Beam Chasing**: Synchronizes writes with the panel's internal scanline via command `0x45`, pushing pixels directly behind the refresh beam for 100% tear-free motion.
  * **Panel Refresh Rate Tuning (`tft.applyRefreshChoice()`, `tft.setRefreshStep()`)**: Allows slowing panel oscillators so even 40 MHz SPI boards achieve smooth ~30 FPS full-screen animations.
  * **Ready-to-run Examples**: Includes `Raster_AMK_StressTest`, `RasterBouncingBalls`, and `RasterFireRainSnow` dual-core animated showcases.

* 🛠️ **Universal Custom Hardware Setup via `AMK_User_Setup.h` [NEW in v1.7.0]**:
  * Unlocks AMK_CYD_Universal_TFT for **any custom ESP32, ESP32-S3, or Custom PCB board with external SPI TFTs** (e.g. ESP32-S3 Dev Module + 2.8" Red SPI ILI9341)!
  * **C++ `__has_include` Auto-Discovery**: Simply place `AMK_User_Setup.h` in your sketch directory (project-local) or inside the library folder.
  * **100% `TFT_eSPI` Macro Compatible**: Simply uncomment your configuration lines (`#define ILI9341_DRIVER`, `#define TFT_MOSI 11`, `#define TFT_SCLK 12`, `#define TFT_CS 10`, etc.).
  * **All AMK Power Features Remain Active**: Retains full fast 16-bit sprites, FreeFonts, touch calibration, and LDR moving-average auto-dimming (`#define TFT_LDR 4`).
  * **Zero-Breaking-Change Guarantee**: Omitting `AMK_User_Setup.h` keeps 100% automatic zero-config CYD detection working identically for classic CYD boards.
  * Includes ready-to-run example in `examples/01_Basics/Custom_Hardware_Setup/`.

* 💻 **Ultra-Fast Hardware Text Terminal Companion (`AMK_Terminal.h`) [NEW in v1.6.6]**:
  * Lightweight alternative to heavy GUI frameworks for logging, console output, and telemetry dashboards!
  * **Zero Heap Allocation & Tiny Footprint**: Only **5 KB of static RAM** overhead reserved at startup.
  * **Display Hardware Vertical Scrolling**: Uses panel hardware commands (`VSCRDEF` / `VSCRSADD`) on ILI9341, ST7789, and ST7796 to scroll text at lightning speed without redrawing previous rows.
  * **Rich Typography & Formatting**: Full UTF-8 support, ANSI terminal colors (`CYDR_GREEN`, `CYDR_YELLOW`, etc.), box-drawing characters, and LVGL symbol sets (`LV_SYMBOL_WIFI`, `LV_SYMBOL_AUDIO`, etc.).
  * **Character-Cell Touch Detection**: `term.pollTouch(col, row)` reports touch directly in character grid cells for instantaneous touch button interfaces.
* 🔊 **Onboard Audio & Speaker Control (`tft.enableAudio()`, `tft.playBeep()`) [NEW in v1.6.6]**:
  * Hardware-safe audio support for CYD onboard speakers (8-bit DAC on GPIO 26 + PAM8302 audio amplifier).
  * **Automatic Amp Enable Pin Detection**: Intelligently identifies boards with PAM8302 shutdown control (active LOW on GPIO 4, e.g. ESP32-32E USB-C) vs boards where GPIO 4 is Red LED, preventing LED thrashing.
  * **Pop-Free Turn-On Sequencing**: Parks the DAC at mid-scale (128) and settles coupling caps before asserting amp enable, eliminating audible speaker thumps and boot clicks.
  * **1-Line Tone Generation**: `tft.playBeep(frequency, durationMs)` provides tactile audio click and alert feedback with automatic idle muting to eliminate background hiss.
* 🔋 **Calibrated Battery ADC Telemetry (`tft.getBatteryVoltage()`, `tft.getBatteryPercentage()`) [NEW in v1.6.6]**:
  * High-accuracy battery monitoring for battery-connector CYD models (ESP32-32E 2.8", 3.2", 3.5", 4.0", and ESP32-024).
  * Automatically detects GPIO 34 voltage divider role (`tft.isBatteryPowered()`).
  * Uses ESP32 factory eFuse calibrated millivolts (`analogReadMilliVolts(34)`) with 1:1 divider compensation ($V_{bat} = V_{adc} \times 2$).
  * Built-in percentage calculator (`tft.getBatteryPercentage()`) with Li-ion discharge curve mapping.
* 💾 **1-Line Standard SD Card Mounting (`tft.initSD()`) [NEW in v1.6.6]**:
  * Mounts the onboard microSD / TF slot on universal VSPI lines (**CS: GPIO 5, SCK: GPIO 18, MISO: GPIO 19, MOSI: GPIO 23**) across all CYD models with a single call: `tft.initSD()`.
  * Automatic high-speed 20 MHz audio streaming mode with automatic 4 MHz fallback for reliable card reads.

* 🖼️ **1-Line Hardware JPEG & PNG Decoder Wrapper (`tft.drawJpgFile()`, `tft.drawPngFile()`) [NEW in v1.6.4]**:
  * Streamline image rendering across both Classic ESP32 CYD and ESP32-S3 RGB!
  * Render full-color JPEG and PNG images from **LittleFS, SPIFFS, SD cards, SD_MMC**, or Flash arrays in **1 single line of code**:
    * `tft.drawJpgFile(LittleFS, "/image.jpg", x, y);`
    * `tft.drawPngFile(LittleFS, "/icon.png", x, y);`
    * `tft.drawJpg(jpg_data, jpg_len, x, y);`
    * `tft.drawPng(png_data, png_len, x, y);`
  * **Zero Full-Frame RAM Buffering**: Streams MCU-blocks and scanlines directly into `pushImage()`.
  * Fully supported across both direct screen and off-screen `TFT_eSprite` canvases!
  * **Zero RAM / Flash penalty**: 100% opt-in architecture. If image decoder methods are not called in your sketch, exactly 0 bytes of flash or RAM overhead are incurred.
* ⚡ **Universal ESP32-S3 Sunton vs Waveshare Runtime Auto-Detection [NEW in v1.6.4]**:
  * Seamlessly unifies **Waveshare ESP32-S3-Touch-LCD** (4.3", 5.0", 7.0") and **Sunton ESP32-8048S Series** (8048S043, 8048S050, 8048S070) & **Guition JC8048W550**!
  * Runtime probing checks I2C for the CH422G I/O Expander at address `0x24`:
    * **Waveshare Mode (Expander Found)**: Routes backlight to CH422G IO2, Touch RST to IO1, Touch INT to GPIO 4, I2C to SDA 8 / SCL 9.
    * **Sunton / Guition Mode (Direct GPIO)**: Automatically configures Direct GPIO 2 8-bit LEDC PWM backlight, GT911 Touch on I2C SDA 19 / SCL 20, Touch INT on GPIO 18, and Touch RST on GPIO 38!
  * 8-bit hardware PWM dimming via `tft.setBacklightBrightness()` or `display.setBacklight()` works identically across both board ecosystems!

* 🪄 **1-Line Universal Hardware Auto-Setup (`tft.autoSetup()`) [NEW in v1.6.0]**:
  * Eliminates 30–50 lines of duplicate hardware initialization boilerplate across all sketches!
  * Single call (`tft.autoSetup(3)`) automatically probes and configures:
    * **Display Panel & Bus**: Calls `init()`, sets rotation, enforces `setSwapBytes(true)`, and verifies MADCTL color mapping.
    * **Backlight Pin & 8-Bit PWM**: Dynamically detects GPIO 21 vs GPIO 27 with zero hardcoded pins and zero fallback pins.
    * **LDR Ambient Light Sensor**: Detects GPIO 34 role, configures input, and primes the 10-read moving average filter before the panel turns on.
    * **Active-LOW RGB LED**: Detects Red (GPIO 4 vs 22), Green, and Blue pins, initializes them OFF (`HIGH`), and runs an instant R-G-B boot sequence.
    * **Touch Subsystem**: Probes Resistive (XPT2046) vs Capacitive (GT911/CST820), syncs rotation, and auto-loads persistent NVS calibration.
    * **Serial Diagnostic Audit**: Automatically prints a full hardware specification report at 115200 baud.
* 🎯 **Adaptive Multi-Point Statistical Touch Calibration (`tft.autoCalibrate()`) [NEW in v1.6.0]**:
  * No separate calibration sketch required! Built directly into the library.
  * **Zero boot delay (< 1 ms)** if calibration is already stored in NVS flash.
  * **Zero boot delay (0 ms)** if capacitive touch (CST820 / GT911) is detected.
  * **Adaptive 12-to-30 Point Grid ($4 \times 3$ to $6 \times 5$)**: Runs multi-sample ADC averaging with raw jitter rejection (`JITTER_RAW = 130`, `MIN_SAMPLES = 8`), statistical 2D linear regression (`linfit`), RMS error verification (`ACCEPT_RMS <= 6.0 px`), and hardware mirroring compensation.
  * **Automatic NVS Flash Persistence**: Commits calibrated boundaries and filter parameters to ESP32 NVS flash so subsequent boots load instantly.
  * **Hardware BOOT Pin Override**: Holding the CYD `BOOT` button (GPIO 0) at startup forces re-calibration on demand.
* 💡 **Built-In Ambient Light Auto-Dimming & Sensor Auto-Detection (`tft.adjustBrightness()`) [ENHANCED in v1.6.6]**:
  * **Intelligent Physical LDR Auto-Detection**: Automatically probes GPIO 34 at boot (`tft.probeLdrPresence()`) and during runtime. Intelligently identifies whether an actual photoresistor (CDS) is physically populated on the PCB, or if the pads are empty (e.g. ELEGOO single USB-C 2.8" CYD, battery divider boards, ESP32-S3).
  * **Zero Pitch-Black Dimming on Non-LDR Boards**: On boards without an LDR, automatically locks and maintains the screen backlight at a comfortable, flicker-free default level (`DEFAULT_SUITABLE_BACKLIGHT = 200` / 255 = ~78%) and prevents auto-dimming down to minimum floor (20).
  * **Proven 0-1024 Ambient Lux Mapping**: On LDR-equipped boards, executes the verified moving-average formula `map(average, 0, 1024, 255, 20)` with 4-unit hysteresis deadband.
  * **Query & Custom Fallback**: Provides `tft.hasLdrSensor()`, `tft.getDefaultBacklight()`, and `tft.setDefaultBacklight(level)`.
  * Execute `tft.adjustBrightness()` as the first line of `void loop()` for instant, flicker-free auto-dimming with an integrated 10-sample moving average buffer and 4-unit hysteresis deadband.
* 🚥 **Built-In Universal RGB LED Helpers [NEW in v1.6.0]**:
  * Drive the onboard RGB LED effortlessly without worrying about Active-LOW polarity or pin variants: `tft.setRgbLed(r, g, b)`, `tft.turnLedOff()`, `tft.flashLed()`.
* 🔍 **Runtime Hardware Auto-Probing**:
  * Detects board wiring automatically via passive pull-down probing on the backlight pins.
  * Probes panel identity registers (SDO on GPIO12) at boot to identify ILI9341, ST7789, or ST7796.
  * **Smart 2.8" Silent-MISO Detection**: Probes the onboard LDR (GPIO 34) to cleanly differentiate between Dual-USB ST7789 boards and ELEGOO ILI9341 boards without requiring manual config files.
  * Detects specific board models (`display.modelName()`) and automatically configures color inversion, subpixel order, and touch axis mapping.
* 📦 **100% Self-Contained & Drop-In Compatible**:
  * Provides a complete, standalone `TFT_eSPI` class implementation.
  * Does **not** require installing Bodmer's TFT_eSPI library.
  * Drop-in compatible with existing TFT_eSPI drawing calls (`drawString`, `fillRoundRect`, `fillCircle`, `drawTriangle`, etc.).
* 🔤 **Full Adafruit GFX FreeFonts Support**:
  * Bundles all 48 standard FreeFonts (`FreeSans`, `FreeMono`, `FreeSerif`, `TomThumb`).
  * Drop-in support for `tft.setFreeFont(&FreeSans9pt7b)` and `Free_Fonts.h` shorthand aliases (`FSS9`, `FF17`, etc.).
  * Proportional kerning, baseline alignment, and text measurement across both `tft` and `TFT_eSprite`.
  * Zero-flash bloat: only fonts referenced in your sketch are compiled into flash memory.
* 🧭 **Consistent Landscape Orientation**:
  * Standardized on **Rotation 3** across all library examples, aligning with the physical board design (USB port on the left, MicroSD slot on top).
* 🎨 **Full Off-Screen Sprite Engine (TFT_eSprite)**:
  * **16-bit color** (RGB565 full depth)
  * **8-bit color** (RGB332 low memory)
  * **4-bit color** (16-color indexed palette: run full 240x240 analog gauges in only ~28 KB RAM!)
  * Supports transparent color keying and push-to-display / push-to-sprite.
* 🚀 **Zero-Boilerplate LVGL v8.x & v9.x Support**:
  * Built-in `AMK_CYD_LVGL` helper turns 70+ lines of confusing DMA buffer, display flushing, and touch driver setup into 1 single line (`lvgl.begin(display, touch);`).
  * Features hardware DMA double-buffering in ESP32 internal SRAM for silky-smooth 60 FPS graphics with zero tearing.
  * Bundles a pre-configured fallback (`src/AMK_lv_conf_default.h`) while automatically prioritizing your sketch's own `lv_conf.h` so projects compile immediately with zero conflicts.
* 🎨 **Visual GUI Builder Support (SquareLine Studio & EEZ Studio)**:
  * Design screens visually with drag-and-drop widgets (speedometers, switches, charts, sliders) and export directly to your sketch.
  * Launch full interactive UIs in 1 line (`ui_init();`) without writing complex driver glue code.
  * Pre-configured with enabled Montserrat fonts (10pt to 24pt) for seamless out-of-the-box compiling.
* 🔘 **Full TFT_eSPI_Button Drop-In Compatibility**:
  * Complete implementation of Bodmer's `TFT_eSPI_Button` class (`initButton`, `initButtonUL`, `drawButton`, `contains`, `press`, `justPressed`, `justReleased`).
  * Existing TFT_eSPI sketches with on-screen touch keypads and buttons run immediately out of the box with zero code changes!
* 🌈 **Smooth Linear Color Gradients & Alpha Blending**:
  * Built-in `fillRectVGradient()` (vertical) and `fillRectHGradient()` (horizontal) for modern UI cards, headers, and gauge backgrounds.
  * Fast 16-bit RGB565 `alphaBlend(alpha, fg_color, bg_color)` for smooth overlays and transparencies.
  * Fully supported across both the direct screen and `TFT_eSprite` off-screen buffers.
* 💻 **Visual Studio & PlatformIO Ready**:
  * Bundles official `library.json` manifest and safe include guards for clean compiling and IntelliSense in Visual Studio and VS Code PlatformIO.
* 👆 **Universal XPT2046 Resistive Touch Driver**:
  * Automatically switches between dedicated bit-banging and hardware HSPI SPI bus arbitration.
  * Handles native coordinate rotation and axis swapping transparently.
  * Seamless `tft.getTouch(&x, &y)` and `touch.read(x, y)` support.
* 💾 **Isolated NVS Touch Calibration**:
  * Built-in interactive 4-corner calibration tool.
  * Stores calibrations in distinct NVS namespaces per board model, preventing settings on one board variant from corrupting another.
  * Every sketch loads your tuned calibration on boot with `touch.loadCalibration()`.
* 🛡️ **Clean SPI Separation (SD Card Friendly)**:
  * Display and touch run on **SPI2 (HSPI)**.
  * Leaves **SPI3 (VSPI: GPIO 18, 19, 23, 5)** completely open for high-speed micro-SD card operations without bus conflict!
* 🖥️ **ESP32-S3 Parallel RGB & Capacitive Touch Support**:
  * Direct 16-bit parallel RGB interface with ST7262 controller for 800x480 resolution (4.3", 5.0", and 7.0" screens).
  * Built-in CH422G I2C I/O expander driver (controls backlight PWM, LCD reset, touch reset, LCD power, SD CS).
  * Smooth capacitive multi-touch via Goodix GT911 driver.
* 🌐 **Universal Cross-Platform Abstraction**:
  * Cross-platform aliases `AMK_display` and `AMK_touch` automatically resolve to CYD SPI on standard ESP32, and parallel RGB + capacitive touch on ESP32-S3!
  * Generalized classes: `AMK_S3_RGB_display`, `AMK_S3_touch`, and `AMK_S3_Board`.
  * Complete backward compatibility for existing code (`AMK_CYD_display`, `AMK_CYD_touch`, `ESP32S3_Touch_LCD_7_...`).
* 🛑 **Compile-Time Failsafe Protection**:
  * For CYD boards: asserts compile-time warnings if PSRAM is accidentally enabled or flash is set > 4 MB, preventing boot loops and GPIO16/17 pin conflicts.
  * For ESP32-S3 boards: validates PSRAM availability required for large 800x480 RGB framebuffers.

---

## 📋 Supported Hardware Matrix

* **Dual Touch Controller Engine (Resistive XPT2046 + Capacitive GT911 / CST820)**:
  * Runtime auto-probing on I2C (SDA: 33, SCL: 32) for capacitive touch chips (GT911 at 0x5D/0x14, CST820 at 0x15).
  * Automatically falls back to high-speed SPI XPT2046 resistive touch when capacitive is not present.
  * Completely unified API: `tft.getTouch(&x, &y)` and `touch.read(x, y)` work identically across resistive and capacitive models!
* **Half-Duplex 3-Wire SPI Read on GPIO13 (SDA)**:
  * Automatically probes panel ID registers bidirectionally over GPIO13 for panels lacking SDO wiring (e.g. ESP32-2432S032 ST7789), eliminating blank or distorted screens.
* **Persistent NVS Hardware Overrides (cydrforce)**:
  * Easily save hardware adjustments into ESP32 NVS flash (`cydr_saveOverrides`) for tricky Chinese clone boards: panel type, color order (RGB/BGR), inversion, MADCTL mirroring, SPI clock (40MHz / 27MHz / 20MHz), backlight pin, touch axes, and RGB LED pins.
* **Bus Contention Protection (touchI2cLock)**:
  * Prevents SPI display readbacks from colliding with I2C touch communications when GPIO33 is shared between I2C SDA and unpopulated XPT2046 CS lines.
* **Display Framebuffer Readback Detection (cydr_readback_t)**:
  * Probes and verifies whether pixel memory can be read back over GPIO12 (MISO), GPIO13 (half-duplex SDA), or unavailable (`tft.isReadbackSupported()`, `tft.getReadbackName()`).

### 1. ESP32 Cheap Yellow Display (CYD) Series (Resistive & Capacitive Touch)

| CYD Model | Screen Size | Resolution | Controller | Touch Bus | Backlight Pin | Red LED Pin |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **ESP32-2432S028R** (Dual-USB: Type-C + Micro-USB + LDR) | 2.8" | 240x320 | ST7789 | Dedicated (Bit-bang) | GPIO 21 | GPIO 4 |
| **ESP32-2432S028 / ELEGOO 2.8"** (Single USB-C, no LDR) | 2.8" | 240x320 | ILI9341 | Dedicated (Bit-bang) | GPIO 21 | GPIO 4 |
| **ESP32-32E 2.8"** (USB-C + Batt) | 2.8" | 240x320 | ILI9341 / ST7789 | Dedicated (Bit-bang) | GPIO 21 | GPIO 22 |
| **ESP32-024** (2.4" USB-C + Batt) | 2.4" | 240x320 | ST7789 / ILI9341 | Shared HSPI Bus (X/Y Swap) | GPIO 27 | GPIO 4 |
| **ESP32-32E 3.2"** | 3.2" | 240x320 | ST7789 | Shared HSPI Bus | GPIO 27 | GPIO 22 |
| **ESP32-035** (3.5" USB-C + Batt) | 3.5" | 320x480 | ST7796 | Shared HSPI Bus (X/Y Mirror) | GPIO 27 | GPIO 4 |
| **ESP32-32E 3.5"** | 3.5" | 320x480 | ST7796 | Shared HSPI Bus | GPIO 27 | GPIO 22 |
| **ESP32-32E 4.0"** | 4.0" | 320x480 | ST7796 | Shared HSPI Bus | GPIO 27 | GPIO 22 |
| **ESP32-2432S032** (3.2" CYD) | 3.2" | 240x320 | ST7789 (SDA half-duplex) | Shared HSPI Bus (XPT2046) | GPIO 27 | GPIO 4 |
| **ESP32-2432S032C** (3.2" Capacitive) | 3.2" | 240x320 | ST7789 (SDA half-duplex) | I2C GT911 (SDA 33 / SCL 32) | GPIO 27 | GPIO 4 |
| **ESP32-2432S024C** (2.4" Capacitive) | 2.4" | 240x320 | ILI9341 | I2C CST820 (SDA 33 / SCL 32) | GPIO 27 | GPIO 4 |
| **Guition JC2432W328** (2.8" Capacitive) | 2.8" | 240x320 | ST7789 | I2C CST820 (SDA 33 / SCL 32) | GPIO 27 | GPIO 4 |
| **ESP32-2432S028C** (2.8" Capacitive) | 2.8" | 240x320 | ILI9341 / ST7789 | I2C CST820 (SDA 33 / SCL 32) | GPIO 21 | GPIO 4 |
| **ESP32-3248S035C** (3.5" Capacitive) | 3.5" | 320x480 | ST7796 | I2C GT911 (SDA 33 / SCL 32) | GPIO 27 | GPIO 4 |

### 2. ESP32-S3 Parallel RGB Series (16-bit RGB + GT911 Capacitive Touch)

| Board Model | Screen Size | Resolution | Interface | Driver IC | Touch Controller | Architecture / IO Expander |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Waveshare ESP32-S3-Touch-LCD-7** | 7.0" | 800x480 | 16-bit Parallel RGB | ST7262 | GT911 (Capacitive) | CH422G (I2C SDA: 8, SCL: 9) |
| **Waveshare ESP32-S3-Touch-LCD-5** | 5.0" | 800x480 | 16-bit Parallel RGB | ST7262 | GT911 (Capacitive) | CH422G (I2C SDA: 8, SCL: 9) |
| **Waveshare ESP32-S3-Touch-LCD-4.3** | 4.3" | 800x480 | 16-bit Parallel RGB | ST7262 | GT911 (Capacitive) | CH422G (I2C SDA: 8, SCL: 9) |
| **Sunton ESP32-8048S070 / S050 / S043** | 4.3" - 7.0" | 800x480 | 16-bit Parallel RGB | ST7262 | GT911 (Capacitive) | Direct GPIO (BL: GPIO 2, Touch: 19/20) * |

### 3. ESP32-S3 SPI Displays (Resistive & Capacitive Touch) [NEW in v1.8.1]

| Board Model | Screen Size | Resolution | Controller | Touch Bus | Backlight Pin | Audio / Extra |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **VIEWE UEDX24320028E 2.8"** | 2.8" | 240x320 | ST7789 IPS | I2C CHSC6540 (SDA 1 / SCL 3) | GPIO 13 | Capacitive Touch (RST: 2, Addr: 0x2E) |
| **ES3C28P 2.8"** (Black PCB) | 2.8" | 240x320 | ILI9341V IPS | I2C FT6336 (SDA 16 / SCL 15) | GPIO 45 | ES8311 I2S Audio Codec (0x18) |
| **ES3N28P 2.8"** | 2.8" | 240x320 | ILI9341V IPS | No Touch | GPIO 45 | ES8311 I2S Audio Codec (0x18) |

---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Waveshare ESP32-S3-Touch-LCD-7** | 7.0" | 800x480 | 16-bit Parallel RGB | ST7262 | GT911 (Capacitive) | CH422G (I2C SDA: 8, SCL: 9) |
| **Waveshare ESP32-S3-Touch-LCD-5** | 5.0" | 800x480 | 16-bit Parallel RGB | ST7262 | GT911 (Capacitive) | CH422G (I2C SDA: 8, SCL: 9) |
| **Waveshare ESP32-S3-Touch-LCD-4.3** | 4.3" | 800x480 | 16-bit Parallel RGB | ST7262 | GT911 (Capacitive) | CH422G (I2C SDA: 8, SCL: 9) |
| **Sunton ESP32-8048S070 / S050 / S043** | 4.3" - 7.0" | 800x480 | 16-bit Parallel RGB | ST7262 | GT911 (Capacitive) | Direct GPIO (BL: GPIO 2, Touch: 19/20) * |

> *\* Note on Sunton ESP32-8048S & Guition Series [Fully Automated in v1.6.4]:* Sunton S3 boards route the backlight directly to GPIO 2 PWM, with GT911 touch on I2C pins 19 & 20 (INT: 18, RST: 38). In v1.6.4, `AMK_S3_RGB_Board` automatically detects the absence of CH422G at boot and switches seamlessly to Direct GPIO 2 PWM backlight and GPIO 19/20 I2C bus with zero configuration!

---

## 🛠️ Recommended Arduino IDE Settings

### For ESP32 CYD Boards:
* **Board**: ESP32 Dev Module
* **Upload Speed**: 921600
* **CPU Frequency**: 240MHz (WiFi/BT)
* **Flash Frequency**: 80MHz
* **Flash Mode**: QIO
* **Flash Size**: 4MB (32Mb) *(Do NOT select 8MB or 16MB)*
* **Partition Scheme**: Default 4MB with spiffs or Huge APP (3MB No OTA/1MB SPIFFS)
* **PSRAM**: Disabled *(Do NOT enable PSRAM; CYD boards do not have external PSRAM, and enabling it locks up GPIO16 & GPIO17)*

### For ESP32-S3 Parallel RGB Boards:
* **Board**: `ESP32S3 Dev Module` or `Waveshare ESP32-S3-Touch-LCD-7`
* **Upload Speed**: 921600
* **USB CDC On Boot**: Enabled *(Required for Serial output)*
* **CPU Frequency**: 240MHz
* **Flash Size**: 16MB (or board specific)
* **Partition Scheme**: 16MB Flash (3MB APP/9.9MB FATFS) or Huge APP
* **PSRAM**: OPI PSRAM (or Enabled) *(Mandatory: 800x480 RGB framebuffers require Octal PSRAM; 120MHz recommended if supported, 80MHz standard)*

---

## 📥 Installation

### Method 1: Official Arduino IDE Library Manager (Recommended)
The fastest and easiest way to install and receive automatic updates:
1. In Arduino IDE, open **Tools** ➔ **Manage Libraries...** (or press `Ctrl + Shift + I`).
2. In the search bar, type: **`AMK_CYD_Universal_TFT`**
3. Click **Install**!

### Method 2: Arduino IDE (ZIP Install)
1. Download this repository as a `.ZIP` file from GitHub (`Code` -> `Download ZIP`).
2. Open **Arduino IDE**.
3. Navigate to **Sketch** -> **Include Library** -> **Add .ZIP Library...**
4. Select the downloaded `AMK_CYD_Universal_TFT.zip`.

### Method 3: Git Clone
Clone directly into your Arduino libraries directory:
```bash
# Windows (PowerShell)
cd C:\Users\PSA\Documents\Arduino\libraries
git clone https://github.com/aungmoekhine/AMK_CYD_Universal_TFT.git

# Linux / macOS
cd ~/Documents/Arduino/libraries
git clone https://github.com/aungmoekhine/AMK_CYD_Universal_TFT.git
```

### Method 4: PlatformIO (`platformio.ini`)
```ini
[env:esp32dev]
platform = espressif32
board = esp32dev
framework = arduino
monitor_speed = 115200
upload_speed = 921600
build_flags = 
    -D CORE_DEBUG_LEVEL=0
lib_deps = 
    https://github.com/aungmoekhine/AMK_CYD_Universal_TFT.git
```

---

## 💻 Quick Start Examples

### 1. Cross-Platform Display & Touch (Works on CYD and ESP32-S3!)

```cpp
#include <Arduino.h>
#include <AMK_CYD_Universal_TFT.h>

// Universal driver objects: automatically resolves to CYD or ESP32-S3 RGB!
AMK_display display;
AMK_touch   touch;
TFT_eSPI    tft;

void setup() {
  Serial.begin(115200);

  // 1-LINE UNIVERSAL HARDWARE AUTO-SETUP (Rotation 3 = Landscape USB left)
  // Auto-probes display, backlight PWM, LDR light sensor, active-LOW RGB LED, and touch!
  tft.autoSetup(3);

  // Auto-calibrates uncalibrated resistive touch (< 1 ms if already saved; 0 ms if capacitive)
  tft.autoCalibrate();

  // Draw UI
  tft.fillScreen(TFT_BLACK);
  tft.setTextColor(TFT_GREEN, TFT_BLACK);
  tft.setTextDatum(MC_DATUM);
  tft.drawString("Hello from AMK Universal TFT!", tft.width() / 2, 40, 2);

  char info[96];
  snprintf(info, sizeof(info), "Panel: %s (%dx%d)", 
           display.panelName(), tft.width(), tft.height());
  tft.setTextColor(TFT_CYAN, TFT_BLACK);
  tft.drawString(info, tft.width() / 2, 70, 2);
}

void loop() {
  // First-line execution for smooth ambient light auto-dimming
  tft.adjustBrightness();

  uint16_t x, y;
  // Read touch input
  if (tft.getTouch(&x, &y)) {
    tft.fillCircle(x, y, 3, TFT_YELLOW);
  }
  delay(5);
}
```

---

### 2. ESP32-S3 Parallel RGB & GT911 Capacitive Touch (800x480)

```cpp
#include <Arduino.h>
#include <AMK_CYD_Universal_TFT.h>

// Dedicated ESP32-S3 RGB classes
AMK_S3_RGB_display display;
AMK_S3_touch       touch;
TFT_eSPI           tft;

void setup() {
  Serial.begin(115200);

  tft.init();               // Initializes CH422G IO expander & 16-bit RGB bus
  tft.setRotation(0);       // Native 800x480 landscape
  tft.setBacklight(100);    // Backlight controlled via CH422G PWM

  touch.begin(display);     // GT911 capacitive touch over I2C

  tft.fillScreen(TFT_BLACK);
  tft.fillRectVGradient(0, 0, 800, 60, TFT_NAVY, TFT_BLACK);
  tft.setTextColor(TFT_WHITE, TFT_TRANSPARENT);
  tft.setTextDatum(MC_DATUM);
  tft.drawString("ESP32-S3 800x480 Parallel RGB Touch Demo", 400, 30, 4);
}

void loop() {
  uint16_t x, y;
  if (tft.getTouch(&x, &y)) {
    tft.fillCircle(x, y, 6, TFT_CYAN);
  }
  delay(5);
}
```

---

### 2. Off-Screen Sprite Animation (Flicker-Free)

```cpp
#include <Arduino.h>
#include <AMK_CYD_Universal_TFT.h>

AMK_CYD_display display;
AMK_CYD_touch   touch;
TFT_eSPI        tft;

TFT_eSprite sprite = TFT_eSprite(&tft);

void setup() {
  tft.init();
  tft.setRotation(3); // Landscape (USB left, SD top)
  tft.fillScreen(TFT_BLACK);

  // Create an 80x80 16-bit RGB565 sprite in RAM
  sprite.setColorDepth(16);
  sprite.createSprite(80, 80);
}

void loop() {
  static int angle = 0;
  angle = (angle + 5) % 360;

  // Render into off-screen buffer
  sprite.fillSprite(TFT_NAVY);
  sprite.drawRect(0, 0, 80, 80, TFT_CYAN);
  
  float rad = angle * 0.0174533f;
  int xTip = 40 + (int)(cos(rad) * 30.0f);
  int tipY = 40 + (int)(sin(rad) * 30.0f);
  sprite.drawLine(40, 40, xTip, tipY, TFT_YELLOW);

  // Push buffer to display in one fast burst
  sprite.pushSprite(120, 80);

  delay(20);
}
```

---

### 3. Beautiful Typography with FreeFonts

```cpp
#include <Arduino.h>
#include <AMK_CYD_Universal_TFT.h>

AMK_CYD_display display;
AMK_CYD_touch   touch;
TFT_eSPI        tft;

void setup() {
  tft.init();
  tft.setRotation(3); // Landscape (USB left, SD top)
  tft.fillScreen(TFT_BLACK);

  // 1. Direct font pointer:
  tft.setFreeFont(&FreeSans9pt7b);
  tft.setTextColor(TFT_CYAN, TFT_BLACK);
  tft.drawString("FreeSans 9pt Regular", 20, 30);

  // 2. Shorthand macro from Free_Fonts.h:
  tft.setFreeFont(FSSB12); // FreeSans Bold 12pt
  tft.setTextColor(TFT_YELLOW, TFT_BLACK);
  tft.drawString("FreeSans Bold 12pt", 20, 65);

  // 3. Print / println cursor streams:
  tft.setFreeFont(FM9);    // FreeMono 9pt
  tft.setTextColor(TFT_GREEN, TFT_BLACK);
  tft.setCursor(20, 110);
  tft.print("CPU: 240MHz | Temp: ");
  tft.println(23.5);

  // 4. Reset to classic GLCD 5x7 font:
  tft.setFreeFont(NULL);
  tft.setTextColor(TFT_WHITE, TFT_BLACK);
  tft.drawString("Back to classic fixed-pitch font", 20, 150);
}

void loop() {}
```

---

### 4. High-Performance UI with LVGL (Zero-Boilerplate)

`AMK_CYD_Universal_TFT` includes a built-in hardware bridge for **LVGL (Light and Versatile Graphics Library)**, turning 70+ lines of confusing DMA buffer, display flushing, and touch driver setup into **1 single line**:

#### 📥 Easy Setup (Supports LVGL v8.x & v9.x):
1. In Arduino IDE, open **Tools** -> **Manage Libraries...** (or `Ctrl+Shift+I`).
2. Search for **`lvgl`** and click **Install** (*Both LVGL v8.x and v9.x are fully supported!*).
3. In your sketch, `#include <AMK_CYD_LVGL.h>` and call `lvgl.begin(display, touch);`!

> [!NOTE]
> **Non-Conflicting LVGL Configuration (`AMK_lv_conf_default.h`)**: `AMK_CYD_Universal_TFT` bundles a ready-to-use fallback configuration (`src/AMK_lv_conf_default.h`) while automatically prioritizing any custom `lv_conf.h` in your sketch or project folder via `__has_include`. Your sketches compile immediately out of the box without colliding with project-specific LVGL settings!

```cpp
#include <Arduino.h>
#include <AMK_CYD_Universal_TFT.h>
#include <AMK_CYD_LVGL.h> // Includes official LVGL automatically!

AMK_CYD_display display;
AMK_CYD_touch   touch;
TFT_eSPI        tft;
AMK_CYD_LVGL    lvgl;

void setup() {
  tft.init();
  tft.setRotation(3); // Landscape (USB left, SD top)
  tft.setBacklight(100);

  touch.begin(display);
  touch.setRotation(3);
  touch.loadCalibration();

  // 1-Line LVGL Initialization:
  // Automatically allocates DMA draw buffers in internal SRAM,
  // configures RGB565 byte-swapping, and maps touch pointers!
  lvgl.begin(display, touch);

  // Now create ANY official LVGL widget (buttons, sliders, gauges, charts):
  lv_obj_t *btn = lv_btn_create(lv_scr_act());
  lv_obj_center(btn);
  lv_obj_t *lbl = lv_label_create(btn);
  lv_label_set_text(lbl, "Hello CYD!");
}

void loop() {
  lvgl.tick(); // Handles LVGL timers, animations, and touch events
  delay(5);
}
```

> [!TIP]
> **Why keep LVGL in Library Manager?**  
> Unlike display hardware drivers, LVGL is a 60+ MB operating system UI framework with hundreds of widgets and animations. Keeping it in the Library Manager prevents your project from becoming bloated, avoids duplicate symbol conflicts with other libraries, and lets you update LVGL directly whenever new upstream bug fixes are released!

---

### 5. Visual Drag-and-Drop GUI Design (SquareLine Studio & EEZ Studio)

Want to design your CYD touch interface visually without hand-coding pixel coordinates? `AMK_CYD_Universal_TFT` provides drop-in support for **[SquareLine Studio](https://squareline.io/)** and **[EEZ Studio](https://www.envox.hr/eez/eez-studio/)**:

1. **Design Visually**: Open SquareLine Studio or EEZ Studio, set resolution to `320x240` (or `480x320`), and drag & drop buttons, sliders, arc dials, and charts onto the screen.
2. **Export UI Files**: Click **Export** ➔ **Export UI Files** and place the generated `ui.h`, `ui.c`, and assets directly into your Arduino sketch folder.
3. **Control Real Hardware**: Connect UI sliders to LCD backlight PWM, switches to onboard LEDs, and dials to sensor telemetry:

```cpp
#include <Arduino.h>
#include <AMK_CYD_Universal_TFT.h>
#include <AMK_CYD_LVGL.h>
#include "ui.h" // Exported from SquareLine or EEZ Studio!

AMK_CYD_display display;
AMK_CYD_touch   touch;
TFT_eSPI        tft;
AMK_CYD_LVGL    lvgl;

// 1. Backlight Slider Event: Controls physical CYD LCD backlight PWM!
void ui_event_slider_brightness(lv_event_t * e) {
    lv_obj_t * slider = (lv_obj_t *)lv_event_get_target(e);
    int32_t val = lv_slider_get_value(slider);
    display.setBacklight((uint8_t)val); // 0-100% PWM brightness
    char buf[16];
    snprintf(buf, sizeof(buf), "%d%%", (int)val);
    lv_label_set_text(ui_LabelBrightValue, buf);
}

// 2. Onboard RGB LED Switch Event: Toggles the CYD onboard LED!
void ui_event_switch_led(lv_event_t * e) {
    lv_obj_t * sw = (lv_obj_t *)lv_event_get_target(e);
    bool state = lv_obj_has_state(sw, LV_STATE_CHECKED);
    uint8_t pin = display.redLedPin();
    pinMode(pin, OUTPUT);
    digitalWrite(pin, state ? LOW : HIGH); // Active-low (LOW = ON)
}

void setup() {
  tft.init();
  tft.setRotation(3);
  tft.setBacklight(100);

  touch.begin(display);
  touch.setRotation(3);
  touch.loadCalibration();

  // 1-line LVGL initialization & DMA double-buffering
  lvgl.begin(display, touch);

  // Initialize visual GUI!
  ui_init();
}

void loop() {
  lvgl.tick(); // Keeps touch events, timers, and animations running
  delay(5);
}
```
> [!TIP]
> Open **File** ➔ **Examples** ➔ **AMK_CYD_Universal_TFT** ➔ **`05_LVGL_and_Visual_GUI`** ➔ **`VisualGUI_QuickStart`** to try this full interactive smart room dashboard right now!

---

## 🔤 Typography & Font Reference Guide

`AMK_CYD_Universal_TFT` includes two typography engines to give you complete design flexibility:

### 1. Vector FreeFonts (Smooth Anti-Aliased Look)
Bundled out of the box in `src/Fonts/GFXFF/` with **zero flash bloat** (unused fonts are stripped automatically by the compiler linker):

| Family | Available Sizes | Common Shorthand Macros | Approx. Height | Recommended Uses |
|:---|:---:|:---|:---:|:---|
| **FreeSans** | 9pt, 12pt, 18pt, 24pt | `FSS9`, `FSS12`, `FSS18`, `FSS24`<br>`FSSB9`, `FSSB12` (Bold)<br>`FSSO9`, `FSSBO12` (Oblique) | 14px – 34px | UI cards, headers, sleek modern telemetry |
| **FreeMono** | 9pt, 12pt, 18pt, 24pt | `FM9`, `FM12`, `FM18`, `FM24`<br>`FMB9`, `FMB12` (Bold) | 14px – 34px | Fixed-width data, terminal consoles, code readouts |
| **FreeSerif** | 9pt, 12pt, 18pt, 24pt | `FS9`, `FS12`, `FS18`, `FS24`<br>`FSB9`, `FSB12` (Bold)<br>`FSI9`, `FSBI12` (Italic) | 14px – 34px | Elegant classic labels, decorative titles |
| **TomThumb** | Micro (~5px) | `TT1` | ~6px | Ultra-dense telemetry, compact data logs |

### 2. Classic Built-In 5×7 Bitmap Font
Selected whenever FreeFonts are disabled via `tft.setFreeFont(NULL)`:

| Setting | Character Size | Best For |
|:---:|:---:|:---|
| `setTextSize(1)` | **6 × 8 px** | Compact telemetry (e.g. `Heap: 290KB`, small touch coords) |
| `setTextSize(2)` | **12 × 16 px** | Standard tabs, buttons, and alert text |
| `setTextSize(3)` | **18 × 24 px** | Medium dashboard readouts |
| `setTextSize(4..8)`| **24×32 up to 48×64 px** | High-visibility fullscreen counters |

> [!TIP]
> **Pro-Tip: Scaling FreeFonts to Giant Sizes**  
> `setTextSize(scale)` works seamlessly with FreeFonts too! If you need massive numbers (e.g. a 48pt speedometer, huge digital clock digits, or fullscreen temperature gauge), scale a 24pt font by `2`:
> ```cpp
> tft.setFreeFont(&FreeSans24pt7b);
> tft.setTextSize(2); // Multiplies 24pt to 48pt (~68 pixels tall!)
> tft.drawString("98.6°", 40, 60);
> tft.setTextSize(1); // Reset back to standard 1x scale
> ```

---

## 🎯 Touch Calibration & Noise Filters

Resistive touch screens vary physically between individual manufacturing batches. This library includes a dedicated calibration app in `examples/02_Touch_and_Calibration/TouchCalibration/TouchCalibration.ino`:

1. Open **File** -> **Examples** -> **AMK_CYD_Universal_TFT** -> **02_Touch_and_Calibration** -> **TouchCalibration**.
2. Upload to your CYD board.
3. Tap each of the 4 crosshairs using a stylus or precise tap.
4. Adjust the **Pressure** and **Jump Filter** sliders to eliminate jitter.
5. Tap **SAVE** in the top right.
6. The calibration is permanently written into the ESP32's **NVS Flash** under that board's dedicated namespace.
7. Now every sketch calling `touch.loadCalibration()` will automatically use your tuned calibration!

---

## 📌 Pinout & Bus Mapping Reference

### Display & Touch Bus (HSPI - SPI2)
* **SCK / Clock**: GPIO 14
* **MOSI**: GPIO 13
* **MISO / SDO**: GPIO 12
* **TFT CS**: GPIO 15
* **TFT DC**: GPIO 2
* **Backlight**: GPIO 21 (2.8" Own-Touch) or GPIO 27 (2.4", 3.2", 3.5", 4.0" Shared-Touch) — *Query via `display.backlightPin()`*
* **Touch CS**: GPIO 33
* **Touch IRQ**: GPIO 36

### MicroSD Card Bus (VSPI - SPI3 - Dedicated)
* **SD SCK**: GPIO 18
* **SD MISO**: GPIO 19
* **SD MOSI**: GPIO 23
* **SD CS**: GPIO 5

### Onboard Peripherals
* **RGB LED**:
  * **Red**: GPIO 4 or GPIO 22 — *Query via `display.redLedPin()`*
  * **Green**: GPIO 16 (17 on ESP32-024 / ESP32-035) — *Query via `display.greenLedPin()`*
  * **Blue**: GPIO 17 (16 on ESP32-024 / ESP32-035) — *Query via `display.blueLedPin()`*
* **LDR (Light Dependent Resistor)**: GPIO 34 (ADC1_CH6)
* **Buzzer / Audio**: GPIO 26 (DAC)

---

## ❓ Frequently Asked Questions (FAQ)

### Q: Screen appears mirrored horizontally
The library automatically differentiates between 2.8" ILI9341 boards (e.g. ELEGOO 2-Pack) and ST7789 boards (Dual-USB). If you ever need to manually toggle horizontal mirroring for a custom panel, call:
```cpp
tft.setMirrorX(true);  // or false to unmirror
```

### Q: Can I manually force a specific display panel?
Yes. Call `setPanel()` before `tft.init()`:
```cpp
tft.setPanel(CYDR_PANEL_ILI9341); // Force ILI9341
// or tft.setPanel(CYDR_PANEL_ST7789); // Force ST7789
tft.init();
```

### Q: Colors look inverted (White is Black, Red is Cyan)
The library automatically handles hardware inversion via `_needsInversion()`. If using a rare non-standard replacement panel, call `tft.invertDisplay(true);` or `tft.invertDisplay(false);`.

### Q: Red and Blue colors are swapped (BGR vs RGB)
Call `tft.setBGR(true);` or `tft.setBGR(false);` to flip the subpixel order.

### Q: Touch coordinates are misaligned
Upload and run the `02_Touch_and_Calibration/TouchCalibration` example from this library, follow the crosshair prompts, and tap **SAVE**.

### Q: CYD Board boot loops with CORRUPT HEAP or PSRAM errors
In your Arduino IDE menu, make sure **Tools** -> **PSRAM** is set to **Disabled**. Classic CYD boards do not have external PSRAM chips.

### Q: ESP32-S3 RGB Display fails to compile or shows black screen
For ESP32-S3 Parallel RGB boards (4.3", 5.0", 7.0"):
1. Set **Tools** -> **PSRAM** to **"OPI PSRAM"** (or "Enabled"). The 800x480 double-framebuffers require PSRAM.
2. Set **Tools** -> **USB CDC On Boot** to **"Enabled"** to view `Serial.print()` output.
3. Select **Board**: `Waveshare ESP32-S3-Touch-LCD-7` or `ESP32S3 Dev Module`.

### Q: Horizontal lines, screen tearing, or flickering glitches on 800x480 RGB panels
On large 800x480 dot-clock RGB panels, the ESP32-S3 must continuously stream ~30-40 MB/s from external PSRAM to the display. If the PSRAM bus is saturated by Wi-Fi, CPU, or flash writes, the display DMA buffer can briefly starve, causing visual flicker or drift.
* Follow the [ESP32-S3 RGB Performance & Stability Guidelines](#-esp32-s3-rgb-800x480-performance--stability-guidelines) below to completely eliminate glitches.

---

## 🏎️ ESP32-S3 RGB (800x480) Performance & Stability Guidelines

Driving a large 800x480 dot-clock RGB panel (Waveshare & Sunton 4.3", 5.0", 7.0") requires moving **~768 KB per frame** (over **30 Megabytes per second** at 40 FPS) over the ESP32-S3's external PSRAM bus. Because the ESP32-S3 lacks a hardware priority arbiter between the CPU, Wi-Fi, and display DMA, heavy concurrent memory access can occasionally cause DMA underflow (manifesting as horizontal tearing, shifting, or flickering bands).

To ensure smooth, glitch-free graphics, follow these recommended practices:

### 1. Arduino IDE / PlatformIO PSRAM Settings
* **PSRAM Mode**: Always select **"OPI PSRAM"** (Octal SPI). Never use Quad SPI for 800x480 panels.
* **PSRAM Frequency**: If your board has an ESP32-S3 N8R8 or N16R8 module, set PSRAM Speed to **120 MHz** (or 80 MHz fallback). A 120 MHz Octal bus provides ~120 MB/s bandwidth, giving the display plenty of breathing room.
* **CPU Frequency**: Keep set to **240 MHz**.

### 2. Protect Against SPI Flash / LittleFS Stalls
During SPI Flash write operations (`LittleFS`, `SPIFFS`, or EEPROM/NVS commits), the ESP32 CPU cache is temporarily disabled, stalling PSRAM reads and causing visible scanline tearing.
* **Solution**: Wrap your file/flash operations using the built-in flash message helper:
  ```cpp
  // Displays a lightweight SRAM-based message or blank screen while flash writes:
  display.beginFlashMessage("SAVING DATA...");
  // ... perform your LittleFS / Flash write ...
  display.endFlashMessage();
  ```

### 3. Place Dynamic Sprites & Buffers in Internal SRAM
* **Why**: The bounce-buffer copy task runs at high priority during display refresh. Reading sprite data out of external PSRAM during the refresh cycle adds bus contention and cache misses.
* **Solution**: Keep small dynamic sprites, icons, and gauge overlays in internal SRAM (`MALLOC_CAP_INTERNAL`):
  ```cpp
  uint16_t* spriteBuf = (uint16_t*)heap_caps_malloc(width * height * 2, MALLOC_CAP_INTERNAL | MALLOC_CAP_8BIT);
  ```

### 4. Isolate Display and Wi-Fi Cores
* By default, `AMK_CYD_Universal_TFT` pins the RGB bounce-fill task to **Core 1** (`LCD7_BOUNCE_FILL_OTHER_CORE 0`).
* Keep heavy Wi-Fi / Bluetooth networking tasks pinned to **Core 0** (the FreeRTOS PRO CPU default). This ensures that heavy network packet processing never preempts the time-critical display refresh task.

### 5. Tune Pixel Clock (`pclk_hz`) for Extreme Wi-Fi / TLS Loads
* If your sketch runs heavy continuous Wi-Fi encryption (e.g., HiveMQ TLS / HTTPS streaming) and you notice occasional scanline jitter:
  * Lowering the panel pixel clock from 16-18 MHz down to **12 MHz - 14 MHz** reduces PSRAM bandwidth demand by **25% - 30%**.
  * The screen will still update at a fluid ~30-35 FPS, completely eliminating DMA underflow under heavy network loads.

---

## 📂 Included Examples (Organized by Learning Progression)

Examples are grouped into six progressive folders inside `examples/` (and under **File → Examples → AMK_CYD_Universal_TFT** in the Arduino IDE) with redundant templates consolidated:

### `01_Basics` — Hardware bring-up, auto-probing & custom pinouts
| Example | Description |
|:---|:---|
| **`QuickStart`** | Minimal boilerplate template showcasing 1-line `tft.autoSetup(3)`, `tft.autoCalibrate()`, centered FreeFont status display, and a touch dot drawing loop. |
| **`Universal_AutoConfig`** | **Consolidated Master Auto-Configuration Reference**. Combines 1-line `tft.autoSetup(3)` probing, responsive 6-card hardware telemetry grid, LDR ambient auto-dimming, 7-color MADCTL verification bar, and interactive touch canvas with RGB LED sync. |
| **`BoardDetect`** | Standalone hardware detection and diagnostic tool. Probes board model, panel controller, resolution, diagonal size, touch architecture, readback channel, and RGB LED pins. |
| **`Custom_Hardware_Setup`** | **Universal Custom Hardware Setup via `AMK_User_Setup.h`**. Complete working showcase demonstrating custom pin mapping, external SPI display bring-up (ESP32 / ESP32-S3), LDR auto-dimming on custom ADC pins, and touch test pad. |

### `02_Touch_and_Calibration` — Resistive/capacitive touch & UI buttons
| Example | Description |
|:---|:---|
| **`TouchCalibration`** | Interactive multi-stage resistive touch calibration tool with crosshair capture, pressure thresholding, jump filters, live test canvas, and persistent NVS Flash storage. |
| **`BasicTouchDemo`** | Full touch diagnostic canvas displaying real-time `(X, Y)` touch coordinates, crosshair tracking, pressure values, and screen boundary checks. |
| **`ButtonDemo`** | Drop-in Bodmer `TFT_eSPI_Button` showcase featuring interactive touch buttons with press/release states, inverted click feedback, and onboard RGB LED / backlight controls. |

### `03_Graphics_and_Fonts` — Typography, gradients, sprites & image decoders
| Example | Description |
|:---|:---|
| **`FreeFontDemo`** | Comprehensive 5-page typography showcase covering font families, proportional point sizes, giant vector scaling (`setTextSize(2)`), text datum anchors, and sprite telemetry. |
| **`GradientDemo`** | Linear color gradients (`fillRectVGradient`, `fillRectHGradient`) and 16-bit RGB565 alpha blending (`alphaBlend`) with frosted-glass HUD cards, theme cycling, and RGB LED sync. |
| **`SpriteDemo`** | High-performance 5-tab off-screen `TFT_eSprite` dashboard (`METER` analog gauge + brightness slider, `WAVE` oscilloscope buffer, `RGB/LDR` tester, `DRAW` canvas, and `LOGO` telemetry). |
| **`ImageDecoderDemo`** | Universal 1-line JPEG & PNG hardware decoder showcase (`tft.drawJpgFile()`, `tft.drawPngFile()`, `drawJpg()`, `drawPng()`) from Flash PROGMEM, LittleFS, SPIFFS, and SD cards. |

### `04_Peripherals_and_Terminal` — Hardware text console & DAC audio
| Example | Description |
|:---|:---|
| **`Terminal_Console_Demo`** | Ultra-fast 5 KB static RAM hardware-scrolling console (`AMK_Terminal.h`) with panel vertical scrolling (`VSCRDEF`/`VSCRSADD`), UTF-8/ANSI colors, battery ADC telemetry, beep feedback, and character-cell touch buttons. |
| **`MP3Player`** | SD card MP3 player utilizing `ESP8266Audio`, 8-bit DAC continuous DMA streaming, PAM8302 amplifier pop-free enable/disable sequencing (`tft.enableAudio()`), 1-line SD mounting (`tft.initSD()`), and an LVGL 9 touch UI. |

### `05_LVGL_and_Visual_GUI` — LVGL v8/v9 & SquareLine / EEZ Studio workflows
| Example | Description |
|:---|:---|
| **`LVGL_QuickStart`** | Minimal LVGL v8/v9 integration boilerplate using `AMK_CYD_LVGL` for automated DMA double-buffered display flushing and touch pointer mapping. |
| **`VisualGUI_QuickStart`** | Drag-and-drop visual GUI template compatible with SquareLine Studio and EEZ Studio featuring a temperature arc dial, live backlight PWM slider, and RGB LED switch. |

### `06_Raster_and_Platform_Specific` — 80 MHz stress tests, scanline raster & ESP32-S3 RGB
| Example | Description |
|:---|:---|
| **`Raster_AMK_StressTest`** | Certified 80 MHz SPI bus stress test (`tft.stressTest()`) with NVS persistence, runtime clock switching, and tear-free scanline beam chasing. |
| **`RasterBouncingBalls`** | Teaching demo for zero-framebuffer, tear-free raster animation synchronized to panel scanline `0x45` with interactive refresh-rate tuning. |
| **`RasterFireRainSnow`** | Multi-scene unbuffered raster animation (campfire, sunset thunderstorm, snowfall) running dual-core DMA bounce buffers with zero full-screen framebuffer. |
| **`ESP32_S3_RGB_Touch_Demo`** | Dedicated ESP32-S3 parallel RGB (800×480 ST7262) and GT911 capacitive multi-touch showcase with direct framebuffer rendering and `TFT_eSPI_Button` controls. |
---

## 📝 Release History & Changelog

### v1.8.3 (Expanded Verified Hardware Profiles Database)
* 🧩 **6 Hardware-Verified (`measured`) Board Profiles Added (`src/AMK_Hardware_Profiles.h`)**:
  * Added 6 verified board profiles without altering any existing verified color tables or MADCTL mappings:
    * **LCDWIKI E32R28T**: 2.8" ESP32-32E (`ILI9341V`, `XPT2046` dedicated bus)
    * **LCDWIKI E32R35T**: 3.5" ESP32-32E (`ST7796`, `XPT2046` shared SPI)
    * **Elecrow CrowPanel 1.28" Round**: ESP32-C3 (`GC9A01` 240x240, `CST816S` + `PI4IOE5V6408`)
    * **Freenove FNK0104N**: 3.5" ESP32-S3 (`ST77922` QSPI, I2C touch)
    * **Guition JC3248W535**: 3.5" ESP32-S3 (`AXS15231B` QSPI + I2C touch)
    * **Elecrow CrowPanel 7.0" DIS08070H**: ESP32-S3 (`ST7262` RGB 800x480, `GT911`)
* 📦 **Package Metadata Updated (`library.properties`, `library.json`, `README.md`)**:
  * Bumped library release version to `v1.8.3`.

### v1.8.2 (ESP-IDF 6.0 / Arduino Core 4.0.0 Compatibility, Custom Setup Fix & CI Verification)
* ⚡ **ESP-IDF 6.0 (Arduino ESP32 Core 4.0.0) RGB Display Compatibility (`chipguy_S3_RGB_display.cpp`)**:
  * Updated `esp_lcd_rgb_panel_config_t` initialization with `#if ESP_IDF_VERSION >= ESP_IDF_VERSION_VAL(6, 0, 0)` to use `.in_color_format = LCD_COLOR_FMT_RGB565`, `.out_color_format = LCD_COLOR_FMT_RGB565`, and `.dma_burst_size = 64`, plus explicit `gpio_num_t` / `GPIO_NUM_NC` casts for all RGB panel pins.
* 🛠️ **Custom Hardware Setup Preprocessor Fix (`chipguy_CYD_resistive_display.h`)**:
  * Fixed `#if !defined(AMK_CUSTOM_SETUP_ACTIVE)` guard placement so `CYDR_TFT_SPI_HOST`, `CYDR_TFT_NATIVE_WIDTH`, `CYDR_TFT_NATIVE_HEIGHT`, `cydr_normalize_rotation()`, and `cydr_panel_t` remain available when `AMK_User_Setup.h` is active.
* 🖥️ **ESP32-S3 RGB Demo & Automated CI Workflow**:
  * Added `#define AMK_USE_RGB_PANEL` to `ESP32_S3_RGB_Touch_Demo.ino` for out-of-the-box compiling on generic `ESP32S3 Dev Module` targets.
  * Added `.github/workflows/compile.yml` to automatically compile-check all 19 ESP32 CYD and ESP32-S3 examples on GitHub Actions.

### v1.8.1 (Decoupled Compilation Architecture, LVGL Config Isolation & Reorganized Examples)
* 🏗️ **Header/Source Decoupling (`AMK_CYD_Universal_TFT.h` & `AMK_CYD_Universal_TFT.cpp`)**:
  * Moved the embedded `_amk_font5x7` PROGMEM glyph table and out-of-line `TFT_eSPI`, `TFT_eSprite`, and `TFT_eSPI_Button` method implementations from the header into `src/AMK_CYD_Universal_TFT.cpp`, accelerating incremental sketch builds and eliminating multi-translation-unit symbol bloat.
* 🛡️ **Non-Conflicting LVGL Configuration (`AMK_lv_conf_default.h`)**:
  * Renamed bundled `src/lv_conf.h` to `src/AMK_lv_conf_default.h` and updated `AMK_CYD_LVGL.h` with `__has_include` precedence so user-supplied `lv_conf.h` configurations always override the library default cleanly.
* ✍️ **Edge-Clipped Text & Synchronous Image Blitting**:
  * Updated `TFT_eSPI::_drawChar()` to detect screen-edge clipping and fall back to safe clipped fills, and ensured synchronous `waitFlush()` / `flushRegion()` row transfers in `pushImage()`.
* 📂 **Reorganized & Deduplicated Example Progression (`01_Basics` – `06_Raster_and_Platform_Specific`)**:
  * Grouped all 19 bundled sketches into 6 progressive Arduino IDE categories and consolidated duplicate `CYD_Universal_AutoConfig` into `01_Basics/Universal_AutoConfig`.

### v1.8.0 (80 MHz SPI Stress Testing, Unbuffered Direct Raster Animation & Scanline Sync Release)
* ⚡ **80 MHz SPI Stress Testing & Dynamic Speed Calibration (`tft.stressTest()`)**:
  * Certified 80 MHz hardware stress testing engine with random pixel noise, serial UART activity, and LED PWM spikes.
  * Automatic persistent speed record storage in NVS flash (`tft.saveSpeedTest()`, `tft.loadSpeedTest()`).
  * Dynamic SPI clock switching at runtime (`tft.changeSpiClock(80000000)` / `tft.setSpiClock()`).
* 🚀 **Direct Unbuffered Raster Animation Engine**:
  * True 0-RAM full-framebuffer streaming using dual 16-row DMA bounce buffers (7.5 KB - 10 KB).
  * Eliminates the traditional 150 KB ESP32 SRAM limitation for high-speed graphics.
* 🎯 **Hardware Beam Chasing & Scanline Synchronization**:
  * Real-time panel scanline tracking via command `0x45` (`readScanline`).
  * Tear-free rendering by pushing graphics directly behind the physical display refresh beam.
* ⏱️ **Panel Oscillator Refresh Rate Tuning (`tft.applyRefreshChoice()`, `tft.setRefreshStep()`)**:
  * Fine-grained control over panel timing (ST7789, ST7796, ILI9341) for flicker-free high-FPS animation.
* 📦 **New High-FPS Animation Examples**:
  * Added `Raster_AMK_StressTest`, `RasterBouncingBalls`, and `RasterFireRainSnow` dual-core animated showcases.

### v1.7.0 (Universal Custom Hardware Setup Release)
* 🛠️ **Universal Custom Hardware Setup (`AMK_User_Setup.h`)**:
  * Unlocks AMK_CYD_Universal_TFT for **any custom ESP32, ESP32-S3, or Custom PCB board with external SPI TFTs** (e.g. ESP32-S3 Dev Module + 2.8" Red SPI ILI9341).
  * **C++ `__has_include` Auto-Discovery**: Simply place `AMK_User_Setup.h` in your sketch directory (project-local) or inside the library folder.
  * **100% `TFT_eSPI` Macro Compatible**: Simply uncomment your configuration lines (`#define ILI9341_DRIVER`, `#define TFT_MOSI 11`, `#define TFT_SCLK 12`, `#define TFT_CS 10`, etc.).
  * **All AMK Power Features Remain Active**: Retains full fast 16-bit sprites, FreeFonts, touch calibration, and LDR moving-average auto-dimming (`#define TFT_LDR 4`).
  * **Dual Setup Mode**: Custom setup when `AMK_User_Setup.h` is present; 100% automatic zero-config CYD detection when omitted.
  * Added new **`Custom_Hardware_Setup`** example sketch.

### v1.6.6 (Hardware Text Terminal, PAM8302 Audio Amp, Battery Telemetry & SD Card Release)
* 💻 **Ultra-Fast Hardware Text Terminal Companion (`AMK_Terminal.h`)**:
  * Lightweight alternative to heavy GUI frameworks for logging, console output, and telemetry dashboards.
  * **Zero Heap Allocation & Tiny Footprint**: Operates entirely within **5 KB of static RAM** reserved at startup.
  * **Display Hardware Vertical Scrolling**: Direct hardware vertical scrolling commands (`VSCRDEF` / `VSCRSADD`) on ILI9341, ST7789, and ST7796 to scroll text at lightning speed without redrawing previous rows.
  * **Rich Typography & Formatting**: Full UTF-8 support, ANSI terminal colors (`CYDR_GREEN`, `CYDR_YELLOW`, etc.), box-drawing characters, and LVGL symbol sets (`LV_SYMBOL_WIFI`, `LV_SYMBOL_AUDIO`, etc.).
  * **Character-Cell Touch Detection**: `term.pollTouch(col, row)` reports touch directly in character grid cells for instantaneous touch button interfaces.
* 🔊 **Onboard Audio & PAM8302 Amplifier Control (`tft.enableAudio()`, `tft.playBeep()`)**:
  * Hardware-safe audio support for CYD onboard speakers (8-bit DAC on GPIO 26 + PAM8302 audio amplifier).
  * **Automatic Amp Enable Pin Detection**: Intelligently identifies boards with PAM8302 shutdown control (active LOW on GPIO 4, e.g. ESP32-32E USB-C) vs boards where GPIO 4 is Red LED (`tft.audioAmpPin()`), preventing LED thrashing.
  * **Pop-Free Turn-On Sequencing**: Parks the DAC at mid-scale (128) and settles coupling caps before asserting amp enable, eliminating audible speaker thumps and boot clicks.
  * **1-Line Tone Generation**: `tft.playBeep(frequency, durationMs)` provides tactile audio click and alert feedback with automatic idle muting to eliminate background hiss.
* 🔋 **Calibrated Battery ADC Telemetry (`tft.getBatteryVoltage()`, `tft.getBatteryPercentage()`)**:
  * High-accuracy battery monitoring for battery-connector CYD models (ESP32-32E 2.8", 3.2", 3.5", 4.0", and ESP32-024).
  * Automatically detects GPIO 34 voltage divider role (`tft.isBatteryPowered()`).
  * Uses ESP32 factory eFuse calibrated millivolts (`analogReadMilliVolts(34)`) with 1:1 divider compensation ($V_{bat} = V_{adc} \times 2$).
  * Built-in percentage calculator (`tft.getBatteryPercentage()`) with Li-ion discharge curve mapping.
* 💾 **1-Line Standard SD Card Mounting (`tft.initSD()`)**:
  * Mounts the onboard microSD / TF slot on universal VSPI lines (**CS: GPIO 5, SCK: GPIO 18, MISO: GPIO 19, MOSI: GPIO 23**) across all CYD models with a single call: `tft.initSD()`.
  * Automatic high-speed 20 MHz audio streaming mode with automatic 4 MHz fallback for reliable card reads.
* 📦 **New Example Sketches**:
  * Added **`Terminal_Console_Demo`**: Showcases 5 KB RAM terminal, ANSI colors, hardware scrolling, battery telemetry, beep feedback, and touch cells.
  * Added **`MP3Player`**: Full-featured SD card MP3 player with DAC continuous DMA, PAM8302 amp sequencing, and LVGL touch UI.
### v1.6.5 (Critical Patch: Heap-Safe PNGdec Engine & Image Decoder Stability)
* 🛡️ **Critical Fix: Heap-Safe PNGdec Allocation (Zero Stack Overflow)**:
  * Dynamically allocates the 42 KB `PNG` decoder structure in Heap RAM via `new (std::nothrow) PNG()`, completely eliminating FreeRTOS 8 KB task stack overflows and watchdog timer reboot loops (`rst:0x8 (TG1WDT_SYS_RESET)`).
  * Automatically frees all allocated RAM (`delete png`) immediately upon scanline completion.
* 🧩 **PNGdec 1.1.6 Driver Compliance**:
  * Updated scanline callback signature to `int (PNGDRAW*)` returning 1, and routed pixel acquisition through `png->getLineAsRGB565`.
* 📐 **JPEG Scanline MCU Row Packing**:
  * Resolved edge distortion and jagged scanline alignment for non-16-divisible JPEGs via row memory packing.
* 📱 **Refined ImageDecoderDemo Example**:
  * Sized all UI cards and typography to fit perfectly within 320x240 CYD displays with zero border clipping, generous margins, and built-in auto-provisioned test bitmaps.

### v1.6.4 (Hardware Decoder & ESP32-S3 Direct-GPIO Universal Release)
* 🖼️ **1-Line Hardware JPEG & PNG Decoder Wrapper (`AMK_Image_Decoder.h`)**:
  * Added high-performance 1-line image loading methods natively on `TFT_eSPI` and `TFT_eSprite`:
    * `tft.drawJpgFile(fs, "/path.jpg", x, y);`
    * `tft.drawPngFile(fs, "/path.png", x, y);`
    * `tft.drawJpg(data, len, x, y);`
    * `tft.drawPng(data, len, x, y);`
  * Zero full-frame RAM buffering: Streams MCU blocks (JPEG) and scanlines (PNG) directly into `pushImage()`.
  * **Heap-Safe PNGdec Engine**: Dynamically allocates the 42 KB decoder structure in heap RAM, completely eliminating 8 KB FreeRTOS task stack overflows and watchdog reboot loops.
  * **MCU Scanline Row Packing**: Guarantees razor-sharp rendering for JPEGs whose dimensions are not exact multiples of 16.
  * Seamless support for LittleFS, SPIFFS, SD, and SD_MMC.
  * Zero RAM or Flash overhead for sketches not calling image decoders (100% opt-in).
* ⚡ **ESP32-S3 Direct-GPIO & Touch Auto-Detection Engine**:
  * Automated runtime probing between Waveshare CH422G I/O Expander architecture and Sunton ESP32-8048S Series / Guition JC8048W550 direct GPIO architecture.
  * Probes CH422G on I2C address `0x24`:
    * If ACK $\rightarrow$ Waveshare Mode (CH422G IO2 backlight, IO1 touch RST, GPIO 4 touch INT, SDA 8 / SCL 9).
    * If NACK $\rightarrow$ Direct GPIO Mode (Direct GPIO 2 LEDC PWM backlight, GT911 touch on SDA 19 / SCL 20, INT GPIO 18, RST GPIO 38).
  * Direct 8-bit PWM dimming via `tft.setBacklightBrightness()` and `display.setBacklight()` works identically across all S3 boards.
  * Dynamic model reflection: `display.modelName()` and `display.boardName()` report exact detected mode.
* 📦 **New Example Sketch (`ImageDecoderDemo`)**:
  * Demonstrates 1-line LittleFS JPEG and PNG image rendering with live touch feedback and fallback placeholders.

### v1.6.3 (Universal Hardware Expansion & Stability Release)
* 🛡️ **Rock-Solid Synchronized Rendering Pipeline**:
  * Enforces strict pre-blit DMA synchronization (display.waitFlush()) and rock-solid scanline buffering across _fill, pushImage, and pushSprite.
  * Completely eliminates DMA memory race conditions, vertical display displacement, and card edge ghosting/duplication on classic CYD resistive & capacitive panels.
* 👆 **Resistive Touch Noise & Ghost-Click Suppression**:
  * Defaulted 7-sample moving median filtering and minimum pressure thresholds in `tft.autoSetup()` (`touch.setFilters(200, 50)`).
  * Eliminates phantom ghost touches, high-impedance ADC jitter, and false release events on XPT2046 resistive panels out of the box.
* 📚 **Universal Hardware Database & Profiles (AMK_Hardware_Profiles.h)**:
  * Comprehensive built-in hardware database extracted and verified against production schematics and the OWLOS flight radar core.
  * Added official model support and pin configurations for:
    * **Elecrow CrowPanel Advance 2.8"**: ESP32-S3 HMI, ST7789 IPS, FT6336U capacitive touch (I2C SDA 15, SCL 16), PWM backlight on GPIO 38.
    * **LCDWIKI ES3C28P 2.8"**: ESP32-S3 N16R8, ILI9341V IPS, FT6336G capacitive touch, onboard WS2812B RGB LED on GPIO 42, PWM backlight on GPIO 45.
    * **NM-CYD-C5 2.8"**: ESP32-C5 CYD form factor, ST7789, XPT2046 resistive touch (CS 1, IRQ 3), WS2812C RGB LED on GPIO 27, backlight on GPIO 25.
    * **Sunton ESP32-8048S050 / Guition JC8048W550C 5.0" RGB**: Direct GPIO 2 backlight fallback, GT911 touch (I2C SDA 19, SCL 20).
    * **Elecrow CrowPanel Advance 5.0" RGB**: ST7262 Parallel RGB, GT911 touch (I2C SDA 15, SCL 16).
  * Added sketch-accessible helper APIs: `tft.getBoardProfile()`, `tft.getAuxLedPin()`, and `tft.getAudioAmpPin()`.
  * Enhanced `tft.printHardwareReport()` with MCU platform info, hardware notes, and onboard peripheral assignments.
* 🖥️ **S3 Parallel RGB & CYD Full API Parity**:
  * Added `nativeWidth()`, `nativeHeight()`, and flexible 6-parameter `flushRegion()` overload to `chipguy_S3_RGB_display.h`, guaranteeing 100% binary-compatible sketch code across both Classic CYD and S3 RGB boards.
* 🔒 **Strict Preservation of Global Hardware Standards (RULE[user_global])**:
  * Color order tables, MADCTL settings, and RGB/BGR definitions remain completely frozen with zero regression risk.
  * Backlight dynamic auto-detection (display.backlightPin()) and LDR 10-read boot priming remain strictly maintained.

### v1.6.2 (PlatformIO & Multi-Core Cross-Compatibility Patch)
* 🛠️ **Universal PlatformIO & VSCode Support**:
  * Resolves all compilation and linking failures when building under VSCode and PlatformIO across standard and bleeding-edge frameworks.
* ⚡ **Cross-Version ESP-IDF & ESP32 Arduino Core Compatibility**:
  * **ESP-IDF v5.5 / v5.3 / v5.1 / v4.4 Guarded SPI Overrides**: Added preprocessor guards around `spi_transaction_t::override_freq_hz`, ensuring seamless builds on IDF 5.3, 5.1, and 4.4 toolchains where this struct member is not defined.
  * **Arduino Core 2.x & 3.x Dual-Mode `analogWriteResolution`**: Added version-aware switching between Core 3.x dual-parameter `analogWriteResolution(pin, bits)` and Core 2.x single-parameter `analogWriteResolution(bits)`.
  * **Dynamic Peripheral Manager Guard**: Wrapped `<esp32-hal-periman.h>` and `perimanClearPinBus(4)` with `#if __has_include(<esp32-hal-periman.h>)`, providing clean fallback for Arduino ESP32 Core 2.0.x toolchains.
  * **C++11 Constexpr Compliance**: Guarded Arduino IDE-specific FQBN validator `cydr_fqbnHasOption()` to avoid C++11 loop syntax restrictions in standard PlatformIO GCC 8 toolchains.

### v1.6.1 (Maintenance & Usability Patch)
* 🐛 **Fixed CYD Backend Minimal Sketch Linker Error**:
  * Added weak symbol fallback (`__attribute__((weak))`) for `chipguy_CYD_resistive_touch touch` in the CYD backend (`AMK_CYD_Universal_TFT.cpp`).
  * Allows end users to write clean minimal sketches with only `TFT_eSPI tft;` without requiring explicit global `AMK_touch touch;` declarations.
* 📱 **Official Model Identification for ESP32-2432S028C (2.8" Capacitive CYD)**:
  * Added `CYDR_MODEL_2432S028C` to `cydr_model_t` enum and runtime detection.
  * 2.8" capacitive CYD boards (CST820 / CST816 on I2C SDA: 33, SCL: 32 with GPIO 21 backlight) are now officially identified as `"ESP32-2432S028C 2.8\""` in the serial hardware audit report instead of `CYDR_MODEL_UNKNOWN`.
* 📋 **ESP32-S3 Parallel RGB Architecture Clarifications**:
  * Documented that the integrated 800x480 parallel RGB driver is tailored for the **Waveshare ESP32-S3-Touch-LCD (CH422G I2C IO Expander)** architecture, detailing the hardware pin differences with Sunton ESP32-8048Sxxx boards (which use direct GPIO 2 PWM backlight and direct touch GPIOs 19/20).

### v1.6.0 (Major Milestone Release)
* 🪄 **1-Line Universal Hardware Auto-Setup Engine (`tft.autoSetup()`)**:
  * Eliminates 30–50 lines of duplicate hardware initialization boilerplate across all sketches!
  * Single call (`tft.autoSetup(rotation)`) completely initializes the board at runtime:
    * **Display Panel & Bus**: Calls `init()`, sets rotation, enforces `setSwapBytes(true)`, and verifies MADCTL color mapping.
    * **Backlight Pin & 8-Bit PWM**: Dynamically detects GPIO 21 vs GPIO 27 with zero hardcoded pins and zero fallback pins.
    * **LDR Ambient Light Sensor**: Detects GPIO 34 role, configures input, and primes the 10-read moving average filter before the panel turns on.
    * **Active-LOW RGB LED**: Detects Red (GPIO 4 vs 22), Green, and Blue pins, initializes them OFF (`HIGH`), and runs an instant R-G-B boot test sequence.
    * **Touch Subsystem**: Probes Resistive (XPT2046) vs Capacitive (GT911/CST820), syncs rotation, and auto-loads persistent NVS calibration.
    * **Serial Diagnostic Audit**: Automatically prints a full hardware specification report at 115200 baud (`printHardwareReport()`).
* 🎯 **Adaptive Multi-Point Statistical Touch Calibration Engine (`tft.autoCalibrate()`)**:
  * Eliminates the need to flash a separate calibration sketch! Built directly into the library.
  * **Zero Boot Overhead (< 1 ms)** if calibration is already stored in NVS flash.
  * **Zero Boot Overhead (0 ms)** if capacitive touch (CST820 / GT911) is detected.
  * **Adaptive 12-to-30 Point Grid ($4 \times 3$ to $6 \times 5$)**: Runs multi-sample ADC averaging with raw jitter rejection (`JITTER_RAW = 130`, `MIN_SAMPLES = 8`) to reject shaky hand movements.
  * Full-screen crosshair guides with sub-pixel visual accuracy.
  * Independent 2D Linear Regression (`linfit`) mapped to native panel dimensions with hardware mirror compensation (`mirrorsX()`, `mirrorsY()`).
  * Strict Statistical RMS and Max Error verification (`ACCEPT_RMS <= 6.0 px`, `ACCEPT_MAX <= 16.0 px`).
  * Automatically commits calibrated boundaries and filter parameters to ESP32 NVS flash (`touch.saveCalibration()` + `touch.saveFilters()`) so subsequent boots load instantly.
  * **Hardware BOOT Pin Override**: Holding the CYD `BOOT` button (GPIO 0) at startup forces re-calibration on demand.
  * Upgraded legacy `calibrateTouch()` API to route directly through the new high-precision multi-point engine.
  * Added `hasTouchCalibration()` inspection helper.
* 💡 **Built-In Ambient Light Auto-Dimming (`tft.adjustBrightness()`)**:
  * Single call as the first line of `void loop()` guarantees smooth, flicker-free auto-dimming with an integrated 10-sample moving average buffer and 4-unit hysteresis deadband.
  * Fully non-blocking and immune to network delays or client handshakes.
* 🚥 **Built-In Universal RGB LED Helpers (Active-LOW Polarity)**:
  * Drive onboard RGB LEDs effortlessly without worrying about Active-LOW polarity or pin variants: `tft.setRgbLed(r, g, b)`, `tft.turnLedOff()`, `tft.flashLed(r, g, b, ms)`, `tft.flashLedSequence()`.
* 🔍 **Comprehensive Hardware Query Getters**:
  * Added direct hardware query methods: `redLedPin()`, `greenLedPin()`, `blueLedPin()`, `hasLdrSensor()`, `isBattery()`, `readBatteryVoltage()`, `modelName()`, `panelName()`, `diagonalTenths()`, `nativeWidth()`, `nativeHeight()`.
* 📦 **New Master Example Sketch (`Universal_AutoConfig`)**:
  * Added `Universal_AutoConfig.ino` master template showcasing pure 1-line auto-probing, responsive UI card telemetry, 7-color verification swatches, interactive touch drawing canvas, and real-time RGB LED synchronization.
* 🔄 **Standardized All Example Sketches & Projects**:
  * Updated all bundled example sketches, `Mini_Weather_Station_2.8_CYD`, and `CYD_FlipClock_Universal_Modified` to adhere strictly to the new v1.6.0 hardware standards.

### v1.5.1
* **Capacitive CYD & Dual Touch Controller Architecture**:
  * Added native auto-probing and support for 5 new boards:
    * **ESP32-2432S032**: 3.2" CYD ST7789 with half-duplex SDA SPI readback.
    * **ESP32-2432S032C**: 3.2" CYD with GT911 capacitive touch on I2C (SDA: 33, SCL: 32).
    * **ESP32-2432S024C**: 2.4" CYD with CST820 capacitive touch on I2C + ILI9341.
    * **Guition JC2432W328**: 2.8" CYD with CST820 capacitive touch on I2C + ST7789.
    * **ESP32-3248S035C**: 3.5" CYD with GT911 capacitive touch on I2C + ST7796.
  * **Dual Touch Controller Engine**: Runtime auto-detection between XPT2046 resistive touch and GT911 / CST820 capacitive touch chips. Seamlessly unifies coordinates and rotations with zero code changes.
* **Half-Duplex 3-Wire SPI Read on GPIO13 (SDA)**:
  * Solved panel identification failure on CYD boards without SDO (GPIO12) lines by reading registers bidirectionally over GPIO13.
* **Persistent NVS Hardware Overrides Engine (cydrforce)**:
  * Store board-level corrections (panel type, color order, inversion, mirror bits, SPI clock, backlight pin, touch axes, and RGB LED pins) in ESP32 NVS flash, permanently correcting clone or uncatalogued boards via calibration.
* **Bus Contention Protection (cydr_touchI2cLock / cydr_touchI2cUnlock)**:
  * Prevents SPI display readbacks from colliding with I2C touch communications when GPIO33 is shared between I2C SDA and unpopulated XPT2046 CS lines.
* **Display Framebuffer Readback Detection (cydr_readback_t)**:
  * Added `tft.isReadbackSupported()` and `tft.getReadbackName()` to inspect hardware framebuffer readback capability (MISO, SDA, or None).
* **Enhanced Touch Calibration & New Example**:
  * Updated TouchCalibration with automatic capacitive touch detection (bypasses resistive 4-point calibration and jumps directly to interactive touch verification).
  * Added new **BoardDetect** standalone diagnostic example tool.

### v1.5.0
* **ESP32-S3 Parallel RGB & GT911 Capacitive Touch Architecture**:
  * Added complete native support for ESP32-S3 parallel RGB LCD displays (Waveshare & Sunton 4.3", 5.0", and 7.0" 800x480 ST7262).
  * Direct 16-bit parallel RGB DMA engine with continuous auto-refresh.
  * Direct framebuffer drawing optimizations for `fillRect`, `drawPixel`, `pushImage`, and `fillScreen`.
  * Expanded internal line buffers to 800px to fully support wide 800x480 resolution without buffer overflow.
* **Universal Cross-Platform Abstraction**:
  * Cross-platform class aliases `AMK_display` and `AMK_touch` automatically resolve to CYD resistive SPI drivers on ESP32, and parallel RGB + capacitive touch on ESP32-S3.
  * Generalized driver classes: `chipguy_S3_RGB_display`, `chipguy_S3_capacitive_touch`, `AMK_S3_RGB_display`, `AMK_S3_touch`, and `AMK_S3_Board`.
* **Integrated CH422G I2C Expander Controller (`AMK_S3_RGB_Board.h`)**:
  * Self-contained driver for the onboard CH422G I/O expander controlling LCD reset, LCD power, touch reset, backlight, and SD CS with FreeRTOS mutex thread-safety.
* **Goodix GT911 Capacitive Multi-Touch Driver (`chipguy_S3_capacitive_touch`)**:
  * Built-in multi-touch driver supporting unified `read(x, y)` coordinate detection and native orientation synchronization.
* **Zero Overhead & 100% Backward Compatibility for Classic CYD**:
  * All S3 code is strictly guarded with `#if defined(CONFIG_IDF_TARGET_ESP32S3)`. Classic CYD compiles produce empty translation units with **0 extra bytes of RAM or Flash overhead**.
* **New Example Sketch**:
  * Added [`ESP32_S3_RGB_Touch_Demo`] showing 800x480 interactive UI cards, gradients, 3 `TFT_eSPI_Button` elements, and real-time capacitive touch tracking.

### v1.4.0
* **Linear Color Gradients & Advanced Effects**:
  * Added `fillRectVGradient(x, y, w, h, color1, color2)`: Fast vertical linear color gradient rendering.
  * Added `fillRectHGradient(x, y, w, h, color1, color2)`: Fast horizontal linear color gradient rendering.
  * Gradients are fully supported on both the direct screen and inside `TFT_eSprite` off-screen buffers.
  * Added `alphaBlend(alpha, fg_color, bg_color)`: High-speed 16-bit RGB565 alpha blending.
  * Added `color16to24(c)`: 16-bit to 24-bit RGB expansion helper.
* **`TFT_eSPI_Button` Datum & Padding State Preservation**:
  * Enhanced `drawButton()` to record and restore `getTextDatum()` and `getTextPadding()` upon completion, preventing interference with surrounding sketch text alignment.
* **Display State Getters**:
  * Added `getTextDatum()` and `getTextSize()` getters to `TFT_eSPI`.
* **New `GradientDemo` Example Sketch**:
  * Features a modern 3-card telemetry UI with linear horizontal & vertical gradients, frosted-glass alpha-blended HUD, interactive theme palette cycling via touch, and onboard RGB LED synchronization.
* **Hardware-Calibrated `ButtonDemo`**:
  * Calibrated header and subtitle font sizes for physical 2.8" and 2.4" CYD screens, eliminating edge overflow.
  * Re-architected status card drawing with full-box clearing to guarantee zero ghosting or residual characters.

### v1.3.1
* **Full `TFT_eSPI_Button` Drop-In Compatibility**:
  * Added complete standalone implementation of Bodmer's `TFT_eSPI_Button` class (`initButton`, `initButtonUL`, `drawButton`, `contains`, `press`, `isPressed`, `justPressed`, `justReleased`, `setLabelDatum`).
  * Existing sketches and community apps that use on-screen touch keypads and buttons now work seamlessly with zero modifications!
  * Added new **`ButtonDemo`** example sketch.
* **Visual Studio & PlatformIO Support**:
  * Added official `library.json` manifest for native PlatformIO dependency management and include path resolution.
  * Added safe `#if __has_include(<lvgl.h>)` guards in `AMK_CYD_LVGL.h` to prevent compiler errors and red squiggles in Visual Studio / PlatformIO projects when LVGL is not installed.

### v1.3.0
* **Visual Drag-and-Drop GUI Support (SquareLine Studio & EEZ Studio)**:
  * Full out-of-the-box compatibility with exported C/C++ code from SquareLine Studio and EEZ Studio.
  * Added new **`VisualGUI_QuickStart`** example featuring a responsive smart thermostat and hardware control dashboard (real-time backlight PWM slider, RGB LED toggle, temperature arc dial).
  * **Expanded Montserrat Typography in `lv_conf.h`**: Enabled Montserrat 10, 12, 14, 16, 18, 20, 22, and 24 to guarantee zero compile errors when importing complex multi-font visual designs.
  * Added visual GUI integration guide and project setup instructions.

### v1.2.1
* **Hardware DMA Synchronization & Tear-Free Rendering**:
  * Implemented true hardware DMA double-buffering in internal SRAM (`_draw_buf_mem1` and `_draw_buf_mem2`).
  * Added explicit `_display->waitFlush()` hardware synchronization before `lv_display_flush_ready()`, completely eliminating horizontal white tearing bars and color inversion artifacts during high-speed rendering.
  * Added explicit C++ pointer cast in `LVGL_QuickStart` event callback for strict compiler compatibility.

### v1.2.0
* **Zero-Boilerplate LVGL Integration Helper (`AMK_CYD_LVGL.h`)**:
  * Added `AMK_CYD_LVGL` class supporting **both LVGL v8.x and v9.x** with runtime version detection (`LVGL_VERSION_MAJOR`).
  * Automatically handles DMA draw buffer allocation in ESP32 internal SRAM, RGB565 byte-swapping (`setSwapBytes`), display flushing (`flushRegion`), and touch pointer mapping (`touch.read`) in 1 line: `lvgl.begin(display, touch);`.
  * **Bundled `lv_conf.h`**: Ships with a pre-configured, optimized `lv_conf.h` so users don't have to manually create or copy configuration files.
  * Preserves 100% backward compatibility with zero RAM/flash overhead for non-LVGL users.
  * Added `LVGL_QuickStart` example.

### v1.1.1 (First Official Public Release)
* **Universal Hardware Probing & Zero Configuration**:
  * Out-of-the-box runtime auto-detection for the entire ESP32 CYD family (2.4", 2.8", 3.2", 3.5", 4.0").
  * Automatic controller probing for ST7789, ILI9341, and ST7796 displays via SPI register reads.
  * Smart 2.8" Silent-MISO probing on LDR (GPIO 34) to automatically differentiate between Dual-USB ST7789 and ELEGOO ILI9341 boards.
  * Automatic backlight pin mapping (GPIO 21 on 2.8", GPIO 27 on other variants) and PWM brightness control (`setBacklight()`).
  * Automatic RGB LED pin detection (GPIO 4 vs GPIO 22).
  * Seamless subpixel color order handling (BGR vs RGB) across all panels with zero manual tweaking.
* **Adafruit GFX / FreeFonts Typography Engine**:
  * Bundled all 48 standard FreeFonts (`FreeSans`, `FreeSerif`, `FreeMono`, `TomThumb`) in `src/Fonts/GFXFF/`.
  * Shorthand macros via `Free_Fonts.h` (`FSS9`, `FSSB12`, `FM18`, `FSB24`, `TT1`, etc.) and direct pointer support (`&FreeSans9pt7b`).
  * Vector font scaling via `setTextSize(scale)` (e.g. 2x scale on 24pt produces ~68px tall hero telemetry numbers).
  * Proportional kerning, accurate baseline and text measurement (`textWidth()`, `fontHeight()`), and text datum anchors (`setTextDatum`).
  * Instant fallback to classic 5x7 fixed-pitch font via `setFreeFont(NULL)`.
  * Seamless support across both the physical display (`tft`) and RAM buffers (`TFT_eSprite`).
* **Full Off-Screen Sprite Engine (`TFT_eSprite`)**:
  * 16-bit RGB565 full color, 8-bit RGB332 low RAM, and 4-bit 16-color indexed palette modes.
  * Eliminates screen flickering with instant DMA/SPI buffer pushes.
* **Universal XPT2046 Resistive Touch Engine**:
  * Automatically handles both dedicated bit-bang pins (2.8") and shared HSPI bus arbitration (2.4", 3.2", 3.5", 4.0").
  * Multi-stage calibration tool (`TouchCalibration`) with model-isolated NVS flash persistence and adjustable noise/jump filters.
* **Standardized Landscape Orientation**:
  * Standardized on **Rotation 3** across all library examples (USB port on left, MicroSD slot on top).
* **Complete Example Suite**:
  * `QuickStart`: Minimal hardware test boilerplate.
  * `Universal_AutoConfig`: Master all-in-one template with 1-line auto-setup and diagnostic swatches.
  * `ImageDecoderDemo`: High-speed 1-line JPEG & PNG image rendering from LittleFS, SD, and Flash arrays.
  * `BasicTouchDemo`: Real-time crosshair coordinates and boundary diagnostics.
  * `TouchCalibration`: 4-corner interactive calibration and NVS flash storage.
  * `SpriteDemo`: High-performance 5-tab dashboard (`METER`, `WAVE`, `RGB/LDR`, `DRAW`, `LOGO`).
  * `FreeFontDemo`: 5-page interactive typography showcase (families, sizes, scaling, datums, smooth sprite telemetry).
  * `ESP32_S3_RGB_Touch_Demo`: 800x480 interactive UI with multi-touch and Sunton/Waveshare auto-detection.

---

## 👤 Author & Acknowledgments

* **Author & Maintainer**: Aung Moe Khine ([@aungmoekhine](https://github.com/aungmoekhine) • [aungmoekhine@gmail.com](mailto:aungmoekhine@gmail.com))
* **Upstream Inspiration & Open-Source Attribution**:
  * **[chipguyhere](https://github.com/chipguyhere)**: Low-level CYD hardware probing routines, backlight detection, touch SPI arbitration, and ESP32-S3 RGB display driver architecture (MIT License).
  * **[TAMC](https://github.com/tamctec/gt911-arduino)**: GT911 capacitive touch driver foundation (Apache-2.0 License).
  * **[Bodmer (TFT_eSPI)](https://github.com/Bodmer/TFT_eSPI)**: Graphics primitive algorithms, color conversions, and off-screen sprite architecture (MIT/FreeBSD License).
  * **[Adafruit Industries](https://github.com/adafruit/Adafruit-GFX-Library)**: Adafruit GFX typography system and FreeFonts (BSD License).
* **License**: MIT License with third-party attribution notices. Free for hobbyist, educational, and commercial projects.
