
## Welcome to the LoBo MicroPython for ESP32
<br>

> This repository can be used to build MicroPython for ESP32 boards/modules with **psRAM** as well as for ESP32 boards/modules **without psRAM.**<br><br>
> *Building on* **Linux**, **MacOS**, **Windows** (including **Linux Subsystem on Windows 10**) and **ARM platforms** (like RaspberyPi and other _fruit_Pi_ systems) **is supported**.<br><br>
> MicroPython works great on ESP32, but the most serious issue is still (as on most other MicroPython boards) limited amount of free memory.<br>
> This repository contains all the tools and sources necessary to **build working MicroPython firmware** which can fully use the advantages of **4MB** (or more) of **psRAM**.<br>
> It is **huge difference** between MicroPython running with **less than 100KB** of free memory and running with **4MB** of free memory.

***
You can discuss about this MicroPython port on its [forum](http://loboris.eu/forum).
***

ESP32 can use external **SPIRAM** (psRAM) to expand available RAM up to 16MB.<br>
It is **highly recommended** to use the board/module with 4MB of psRAM for **MicroPython development**.

**Currently, there are several modules & development boards which incorporates **4MB** of psRAM:**<br>

* [**M5Stack**](http://www.m5stack.com) _Development Kit_, [version with psRAM](https://www.aliexpress.com/store/product/M5Stack-NEWEST-4M-PSRAM-ESP32-Development-Board-with-MPU9250-9DOF-Sensor-Color-LCD-for-Arduino-Micropython/3226069_32847906756.html?spm=2114.12010608.0.0.1ba0ee41gOPji) **`recommended`**, [forum](http://forum.m5stack.com).
* **TTGO T8 V1.1** _board_, available at [eBay](https://www.ebay.com/itm/TTGO-T8-V1-1-ESP32-4MB-PSRAM-TF-CARD-3D-ANTENNA-WiFi-bluetooth/152817184015?hash=item23949d2d0f:g:NxAAAOSwKXdaeBwt) or [AliExpress](https://www.aliexpress.com/item/TTGO-T-Eight-Esp32-SH1106-1-3-inch-OLED-display-5-SDA-4-SCL-IPEX-3D/32853967430.html?spm=2114.search0104.3.60.4e16f3594aPWqv&ws_ab_test=searchweb0_0,searchweb201602_4_10065_10068_10344_10342_10343_10340_10341_10084_10083_10618_10307_10301_10303_5722315_10313_10059_10534_100031_10103_441_10624_442_10623_10622_10621_10620_10142,searchweb201603_40,ppcSwitch_7&algo_expid=b2aa2059-b502-490e-b2b2-a0bf0a77b595-9&algo_pvid=b2aa2059-b502-490e-b2b2-a0bf0a77b595&priceBeautifyAB=0) (with OLED display)
* **ESP-WROVER-KIT** _boards_ from Espressif, available from [ElectroDragon](http://www.electrodragon.com/product/esp32-wrover-kit/), [AnalogLamb](https://www.analoglamb.com/product/esp-wrover-kit-esp32-wrover-module/), ...
* **WiPy 3.0** _board_ from [Pycom](https://pycom.io/product/wipy-3/).
* **TTGO TAudio** _board_ ([eBay](https://www.ebay.com/itm/TTGO-TAudio-V1-0-ESP32-WROVER-SD-Card-Slot-Bluetooth-WI-FI-Module-MPU9250/152835010520?hash=item2395ad2fd8:g:Jt8AAOSwR2RaOdEp))
* **Lolin32 Pro** _board_ from [Wemos](https://wiki.wemos.cc/products:lolin32:lolin32_pro) ([Schematic](https://wiki.wemos.cc/_media/products:lolin32:sch_lolin32_pro_v1.0.0.pdf)) **no longer available**.
* **ESP-WROVER** _module_ from Espressif, available from [ElectroDragon](http://www.electrodragon.com/product/esp32-wrover-v4-module-based-esp32/) and many other vendors.
* **ALB32-WROVER** _module_ (4 MB SPIRAM & 4/8/16 MB Flash) from [AnalogLamb](https://www.analoglamb.com/product/alb32-wrover-esp32-module-with-64mb-flash-and-32mb-psram/).
* **S01**, **L01** and **G01** _OEM modules_ from [Pycom](https://pycom.io/webshop#oem-products).

---

### Features

* MicroPython core based on latest build from [main Micropython repository](https://github.com/micropython/micropython)
* added changes needed to build for ESP32 with psRAM
* Default configuration has **2MB** of MicroPython heap, **20KB** of MicroPython stack, **~200KB** of free DRAM heap for C modules and functions
* MicroPython can be built in **unicore** (FreeRTOS & MicroPython task running only on the first ESP32 core, or **dualcore** configuration (MicroPython task running on ESP32 **App** core)
* ESP32 Flash can be configured in any mode, **QIO**, **QOUT**, **DIO**, **DOUT**
* **BUILD.sh** script is provided to make **building** MicroPython firmware as **easy** as possible
* Internal Fat filesystem is built with esp-idf **wear leveling** driver, so there is less danger of damaging the flash with frequent writes.
* **SPIFFS** and **LittleFS** file systems are supported and can be used instead of **FatFS** in SPI Flash. Configurable via **menuconfig**
* Flexible automatic and/or manual filesystem configuration
* **sdcard** support is included which uses esp-idf **sdmmc** driver and can work in **SD mode** (*1-bit* and *4-bit*) or in **SPI mode** (sd card can be connected to any pins). For imformation on how to connect sdcard see the documentation.
* Files **timestamp** is correctly set to system time both on internal fat filesysten and on sdcard
* **Native ESP32 VFS** support for spi Flash & sdcard filesystems.
* **RTC Class** is added to machine module, including methods for synchronization of system time to **ntp** server, **deepsleep**, **wakeup** from deepsleep **on external pin** level, ...
* **Time zone** can be configured via **menuconfig** and is used when syncronizing time from NTP server
* Built-in **ymodem module** for fast transfer of text/binary files to/from host
* Some additional frozen modules are added, like **pye** editor, **urequests**, **functools**, **logging**, ...
* **Btree** module included, can be Enabled/Disabled via **menuconfig**
* **_threads** module greatly improved, inter-thread **notifications** and **messaging** included
* **Neopixel** module using ESP32 **RMT** peripheral with many new features
* **DHT** module implemented using ESP32 RMT peripheral
* **1-wire** module implemented using ESP32 RMT peripheral
* **i2c** module uses ESP32 hardware i2c driver
* **spi** module uses ESP32 hardware spi driver
* **adc** module improved, new functions added
* **pwm** module, ESP32 hardware based
* **timer** module improved, new timer types and features
* **curl** module added, many client protocols including FTP and eMAIL
* **ssh** module added with sftp/scp support and _exec_ function to execute program on server
* **display** module added with full support for spi TFT displays
* **mqtt** module added, implemented in C, runs in separate task
* **mDNS** module added, implemented in C, runs in separate task
* **telnet** module added, connect to **REPL via WiFi** using telnet protocol
* **ftp** server module added, runs as separate ESP32 task
* **GSM/PPPoS** support, connect to the Internet via GSM module
* **OTA Update** supported, various partitions layouts
* **Eclipse** project files included. To include it into Eclipse goto File->Import->Existing Projects into Workspace->Select root directory->[select *MicroPython_BUILD* directory]->Finish. **Rebuild index**.

---

### ESP32 documentation not related to MicroPython

[ESP-IDF Programming Guide](http://esp-idf.readthedocs.io/en/latest/index.html)<br>
[Espressif Documentation](https://www.espressif.com/en/support/download/documents?keys=&field_type_tid%5B%5D=13)

---

### MicroPython documentation not related to ESP32 port

[MicroPython documentation - pyboard](http://docs.micropython.org/en/latest/pyboard/)<br>
[MicroPython documentation - ESP8266](https://docs.micropython.org/en/latest/esp8266/index.html)

---

```
Internal FS (SPIFFS): Mounted on partition 'internalfs' [size: 2097152; Flash address: 0x1E0000]
----------------
Filesystem size: 1920256 B
           Used: 512 B
           Free: 1919744 B
----------------

FreeRTOS running on BOTH CORES, MicroPython task running on both cores.
Running from partition at 10000, type 0 [MicroPython].

 Reset reason: Power on reset
    uPY stack: 19456 bytes
     uPY heap: 2049088/5536/2043552 bytes (in SPIRAM using malloc)

MicroPython ESP32_LoBo_v3.1.0 - 2018-01-01 on ESP32-WROVER-KIT with ESP32
Type "help()" for more information.
>>> 
```
