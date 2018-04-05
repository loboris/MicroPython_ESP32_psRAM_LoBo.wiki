
# Prebuilt firmwares

<br>

Default configuration is used.

Available firmwares:

| Directory | Description |
| - | - |
| [esp32](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/tree/master/MicroPython_BUILD/firmware/esp32) | MicroPython, single partition layout, 4MB Flash |
| [esp32_ota](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/tree/master/MicroPython_BUILD/firmware/esp32_ota) | MicroPython, dual partition layout, OTA enabled, 4MB Flash |
| [esp32_psram](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/tree/master/MicroPython_BUILD/firmware/esp32_psram) | MicroPython, single partition layout, 4MB Flash & 4MB SPIRAM |
| [esp32_psram_ota](MicroPython_BUILD/firmware/esp32_psram_ota) | MicroPython, dual partition layout, OTA enabled, 4MB Flash & 4MB SPIRAM |
| [esp32_all](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/tree/master/MicroPython_BUILD/firmware/esp32_all) | MicroPython, single partition layout, 4MB Flash, ALL modules included |
| [esp32_psram_all](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/tree/master/MicroPython_BUILD/firmware/esp32_psram_all) | MicroPython, single partition layout, 4MB Flash & 4MB SPIRAM, ALL modules included |


All firmwares are configured with 1 MB SPIFFS file system.<br>
Telnet server, FTP server, mDNS and Mqtt are enabled.

To flash, use **esptool.py**.

You can use the `flash.sh` script, run it in its directory.

**Edit the** `flash.sh` **and set the correct usb port for your board.**
<br><br>

## Download links to the latest firmwares:

<br>

[MicroPython_LoBo_esp32](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/raw/master/MicroPython_BUILD/firmware/MicroPython_LoBo_esp32.zip)

[MicroPython_LoBo_esp32_ota](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/raw/master/MicroPython_BUILD/firmware/MicroPython_LoBo_esp32_ota.zip)

[MicroPython_LoBo_esp32_psram](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/raw/master/MicroPython_BUILD/firmware/MicroPython_LoBo_esp32_psram.zip)

[MicroPython_LoBo_esp32_psram_ota](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/raw/master/MicroPython_BUILD/firmware/MicroPython_LoBo_esp32_psram_ota.zip)

[MicroPython_LoBo_esp32_all](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/raw/master/MicroPython_BUILD/firmware/MicroPython_LoBo_esp32_all.zip)

[MicroPython_LoBo_esp32_psram_all](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/raw/master/MicroPython_BUILD/firmware/MicroPython_LoBo_esp32_psram_all.zip)
