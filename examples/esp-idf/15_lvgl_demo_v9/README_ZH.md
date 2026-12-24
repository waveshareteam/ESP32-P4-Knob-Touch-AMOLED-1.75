# LVGL 性能测试

[English](README.md) | [简体中文](README_ZH.md)

## 功能

使用 Board Manager 管理的显示和触摸设备，在 AMOLED 屏幕上运行 LVGL 性能测试示例。

## 硬件需求

- ESP32-P4-Knob-Touch-AMOLED-1.75 开发板

## 怎么运行

使用[仓库首页](../../../README_ZH.md)列出的 ESP-IDF 版本，然后运行：

```bash
python -m pip install --upgrade esp-bmgr-assist
IDF_TARGET=esp32p4 idf.py bmgr -b esp32_p4_knob_touch_amoled_1_75
idf.py set-target esp32p4 build flash monitor
```

## 预期现象

启动后，AMOLED 屏幕显示 LVGL 性能测试界面。

## 常见问题

暂无。
