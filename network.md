# **network** module

This module provides access to various network related functions and classes.

```python
import network

wlan = network.WLAN(network.STA_IF) # create station interface

wlan.active(True)                 # activate the interface
wlan.scan()                       # scan for access points
wlan.isconnected()                # check if the station is connected to an AP
wlan.connect('essid', 'password') # connect to an AP
wlan.config('mac')                # get the interface's MAC adddress
wlan.ifconfig()                   # get the interface's IP/netmask/gw/DNS addresses
wlan.eventCB()                    # set the callback function for WiFi events

ap = network.WLAN(network.AP_IF)  # create access-point interface
ap.active(True)                   # activate the interface
ap.config(essid='ESP-AP')         # set the ESSID of the access point
# Set the authentication mode and password
ap.config(authmode=network.AUTH_WPA_PSK, password='paSSwoRD')
```
<br>

## WiFi events handling

It is possible to define the **callback function** which is executed on various **WiFi events**.

After the WLAN instance is created, the callback function can be set:

### `wlan.eventCB([cb_func])`

Without argument, returns `True` if the callback function is set or `False` if not.<br>
If **`cb_func`** argument is given, it must be the function object; returns `None`.<br>
If **`None`** is given as the argument, no callbacks will be executed; returns `None`.
<br>

**Callback function**

The callback function receives the 3-items **tuple** argument containing the information about the event:<br>
**`(event_ID, event_description, event_info)`**

`event_ID` is _integer_, ESP32 network event number<br>
`event_description` is _string_ describing the event, or `None` if not availablent<br>
`event_info` is _dictionary_ providing the events parameters or `None` if not available<br>
<br>

**Example:**

```python
import machine, network, utime

# Define the WiFi events callback function
def wifi_cb(info):
    print("[WiFi] event: {} ({})".format(info[0], info[1]))
    if (info[2]):
        print("        info: {}".format(info[2]))

sta_if = network.WLAN(network.STA_IF);

# Set wifi event callback
sta_if.eventCB(wifi_cb)

# Activate WiFi
_ = sta_if.active(True)
_ = sta_if.connect("mySSID", "myPassword")

>>> [WiFi] event: 2 (Station start)                                                                                                         
[WiFi] event: 4 (Station connected to AP)                                                                                                   
        info: {'ssid': 'LoBoInternet', 'channel': 11}                                                                                       
[WiFi] event: 7 (Station got IP from connected AP)                                                                                          
        info: {'ip': '192.168.0.16', 'changed': True}                                                                                       
```

<br>

***

## Classes

[Telnet server](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/telnetserver)<br>
[FTP server](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/ftpserver)<br>
[Mqtt server](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/mqtt)<br>
[mDNS server](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/mdns)<br>
[GSM-PPPoS support](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/gsm)<br>
