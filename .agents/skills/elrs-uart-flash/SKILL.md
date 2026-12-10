---
name: elrs-uart-flash
description: >-
  Flashes ExpressLRS firmware (RX or TX) onto an ESP32 module connected via USB-UART
  (e.g., RadioMaster Ranger Micro 2.4 via CP2102 on /dev/ttyUSB*). Use this skill
  whenever the user asks to flash, upload, or deploy ExpressLRS firmware to a
  connected module over UART/USB.
---

# ExpressLRS UART Flashing Skill

This skill defines the safe, repeatable procedure for detecting a USB-UART ExpressLRS module and flashing either **RX** or **TX** firmware onto it.

## 1. Detect the Target UART Port

Run `pio device list` (outside sandbox if serial/PlatformIO access is restricted) to identify the USB-UART bridge:

```bash
pio device list
```

Look for the module's USB-to-UART chip (for RadioMaster Ranger Micro, this is typically `CP2102 USB to UART Bridge Controller`, VID:PID `10C4:EA60`, on `/dev/ttyUSB0`).

> **Safety Check:** Never flash flight controller ports (such as CubeOrange+ / Pixhawk on `/dev/ttyACM*`). Always verify the port description matches a USB-UART bridge (`/dev/ttyUSB*`) before uploading. If multiple `/dev/ttyUSB*` ports are present, ask the user which port to use.

## 2. Select Firmware Role (RX vs TX) and Hardware Config

Confirm whether the connected module should be flashed as **RX** or **TX** and choose the matching environment and `ELRS_UNIFIED_CONFIG`:

| Role | PlatformIO Environment | `ELRS_UNIFIED_CONFIG` | Wi-Fi AP SSID |
| :--- | :--- | :--- | :--- |
| **RX** (Ranger Micro 1W RX) | `Unified_ESP32_2400_RX_via_UART` | `radiomaster.rx_2400.ranger-micro-rx` | `LAB-RX` |
| **TX** (Ranger Micro TX) | `Unified_ESP32_2400_TX_via_UART` | `radiomaster.tx_2400.ranger-micro` | `Lab-TX` |

## 3. Flash Firmware via UART

### Option A: Build and Flash via PlatformIO (Recommended — flashes bootloader, partitions, boot_app0, and firmware)

Use this when flashing for the first time, switching between TX and RX roles, or after code changes:

```bash
# Flash RX
ELRS_UNIFIED_CONFIG=radiomaster.rx_2400.ranger-micro-rx \
  pio run -d src -e Unified_ESP32_2400_RX_via_UART -t upload --upload-port /dev/ttyUSB0

# Flash TX
ELRS_UNIFIED_CONFIG=radiomaster.tx_2400.ranger-micro \
  pio run -d src -e Unified_ESP32_2400_TX_via_UART -t upload --upload-port /dev/ttyUSB0
```

> **Note:** PlatformIO automatically exports a numbered backup copy to `/run/media/ai/KINGSTON/ELRS/firmware/<RX|TX>-0.XXX.bin` on every build.

### Option B: Flash an Existing Exported `.bin` Directly (Without Rebuilding)

If flashing a specific previously built binary (e.g. `firmware/RX-0.001.bin`) onto an already-partitioned module:

```bash
~/.local/share/uv/tools/platformio/bin/python \
  src/python/external/esptool/esptool.py \
  --chip esp32 --port /dev/ttyUSB0 --baud 460800 \
  --before default_reset --after hard_reset \
  write_flash -z --flash_mode dio --flash_freq 40m --flash_size 4MB \
  0x1000 src/.pio/build/Unified_ESP32_2400_RX_via_UART/bootloader.bin \
  0x8000 src/.pio/build/Unified_ESP32_2400_RX_via_UART/partitions.bin \
  0xe000 src/.pio/build/Unified_ESP32_2400_RX_via_UART/boot_app0.bin \
  0x10000 firmware/RX-0.001.bin
```

## 4. Verify Successful Flash

1. Confirm `esptool.py` reports:
   - `Hash of data verified.`
   - `Hard resetting via RTS pin...`
   - PlatformIO exit status `[SUCCESS]`
2. If upload fails to connect (`Failed to connect to ESP32`), ask the user to check the USB cable (data cable, not charge-only) or hold the module's BOOT button while connecting/resetting.
3. Report the flashed port, role (`RX`/`TX`), firmware version/file, and expected Wi-Fi AP SSID (`LAB-RX` / `Lab-TX`) to the user.
