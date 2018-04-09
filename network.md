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

## Create WLAN instance object:

### wlan = network.WLAN([mode])

Create a WLAN instance object in **STA** (Station) or **AP** (access point) mode.<br>
For `mode` argument use constants `network.STA_IF` or `network.AP_IF`.<br>
If `mode` argument is not given, it defaults to `network.STA_IF`.<br>
WiFi interface is automatically started, it is not necessary to execute `wlan.active(True)`.
<br>

### wlan.active([True|False])

Check the WiFi status if no argument is given.<br>
Returns `True` if WiFi is started, `False` if WiFi is not started.<br><br>
If `False` argument is given, stop the WiFi (it it was started) and free all used resources.<br>
Returns the new WiFi status.<br>
If the ftp and/or telnet services were started, they will be stopped.<br>
Always execute `wlan.active(False)` before changing WiFi operating mode (STA<->AP)<br><br>
If `True` argument is given, start the WiFi (it it was stopped).<br>
Returns the new WiFi status.<br>
The ftp and/or telnet services will **not** be started automatically.<br>

### wlan.isconnected()

If WiFi operates in **STA** mode:<br>
Returns `True` if WiFi interface is connected to AP and has walif IP address, otherwise returns `False`.<br><br>
If WiFi operates in **AP** mode:<br>
Returns `True` if WiFi interface is started and there is at least one station connected, otherwise returns `False`.<br><br>

### wlan.ifconfig([config])

Get or set TCP/IP adapter configuration.<br>
With no argument returns the current configuration as tuple `(ip_address, net_mask, gateway_ip, DNS_ip)`.<br>
If the `config` argument is given (as tuple `(ip_address, net_mask, gateway_ip, DNS_ip)`), set the configuration. Retruns `None`.<br>

### wlan.connect([ap_ssid [, ap_pass [, chan ]]])

Only available if WiFi was started in **STA** mode.<br>
Connects to access point using the given arguments.<br>
For the first connect, at least `ap_ssid` should be given.<br>

### wlan.disconnect()

Only available if WiFi was started in **STA** mode.<br>
Disconnects from the access point.<br>

### wlan.status(arg)

Returns the status for the WiFi characteristic specified by `arg`.<br>
For now only one `arg` can be used: `'stations'` for which a tuple of MAC addresses of the connected stations is returned if WiFi operates in **AP** mode.<br>

### wlan.scan()

Scan WiFi network and return the list of available access points.<br>
Each list entry is a tuple with the following items:<br>
`(ssid, bssid, primary_chan, rssi, auth_mode, auth_mode_string, hidden)`<br>
<br>

***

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
