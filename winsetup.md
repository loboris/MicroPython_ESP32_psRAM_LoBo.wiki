
## Introduction

Windows doesn’t have a built-in “make” environment, so you will need a GNU-compatible environment.<br>
Espressif uses the MSYS2 environment to provide this.<br>
You don’t need to use this environment all the time (you can use Eclipse or some other front-end), but it runs behind the scenes.

## Toolchain Setup

Download the [Windows all-in-one toolchain & MSYS2](https://dl.espressif.com/dl/esp32_win32_msys2_environment_and_toolchain-20180110.zip) zip file from dl.espressif.com

Unzip the zip file to C:\ (or some other location, but this guide assumes C:\) and it will create an msys32 directory with a pre-prepared environment.

## Check it Out

Open a MSYS2 MINGW32 terminal window by running C:\msys32\mingw32.exe.<br>
The environment in this window is a bash shell.<br>

![Mingw32](http://esp-idf.readthedocs.io/en/latest/_images/msys2-terminal-window.png)

**In some cases you may need to restart your PC after first run of** `mingw32.exe` !

Use this window in the following steps setting up development environment for ESP32 MicroPython.

## Setup MicroPython build environment

In open mingw32 window run the folowing commands:
* Clone the repository:<br><br>
`git clone https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo.git`<br><br>
* Change the working directory to `MicroPython_ESP32_psRAM_LoBo/MicroPython_BUILD`<br><br>
`cd MicroPython_ESP32_psRAM_LoBo`<br>
`cd MicroPython_BUILD`<br>
* First you must run `menuconfig` to create the default `sdkconfig` configuration file<br><br>
`./BUILD.sh menuconfig`<br><br>
On first run esp-idf and toolchain wil be unpacked.<br><br>
**You may get false error** `unpacking 'esp-idf' FAILED`.<br>
Just run `./BUILD.sh menuconfig` again, the toolchain will be unpacked successfully.<br><br>
In menuconfig change the com port to windows COMx which is used to comunicate with your ESP32 board.<br>
`→ Serial flasher config → Default serial port`<br>
You don't need to change anything else to build the default firmware. Later, you may want to configure the MicroPython build to better suit your needs.<br><br>
* Builld your MicroPython firmware:<br><br>
`./BUILD.sh all`<br><br>
* and flash it to your ESP32 board:<br><br>
`./BUILD.sh flash`<br><br>
* You may now connect to you board, run:<br><br>
`./BUILD.sh monitor`<br><br>
or use some other serial terminal program, like Putty, to connect to the board.<br>
You can also consult the Build Wiki to learn about more build options.
<br>

> Building on Windows may be quite slow.<br>Use `-jN` option and/or temporarily disable the antivirus program to make it faster.
<br>

***

If you are using **Windows 10**, you can also install [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10) and build the same way as on Linux.<br>
To enable serial port support on the Windows Subsystem for Linux read [this](https://blogs.msdn.microsoft.com/wsl/2017/04/14/serial-support-on-the-windows-subsystem-for-linux/).<br>
The instructions under **Setup MicroPython build environment** are the same.

***
