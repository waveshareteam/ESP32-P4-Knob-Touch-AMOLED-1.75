# LVGL Benchmark

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Runs the LVGL benchmark demo on the Board Manager configured AMOLED display and touch devices.

## Hardware Required

- ESP32-P4-Knob-Touch-AMOLED-1.75 development board

## How to Run

Use the ESP-IDF version listed in the [repository README](../../../README.md), then run:

```bash
python -m pip install --upgrade esp-bmgr-assist
IDF_TARGET=esp32p4 idf.py bmgr -b esp32_p4_knob_touch_amoled_1_75
idf.py set-target esp32p4 build flash monitor
```

## Expected Result

The AMOLED display starts the LVGL benchmark interface after boot.

## Troubleshooting

None yet.
