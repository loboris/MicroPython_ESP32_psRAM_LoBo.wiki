# **network** module

**This module provides access to various network related functions and classes.**

<br>

## Create WLAN instance object:

### wlan = network.WLAN([mode [,active]])

Create a WLAN instance object in **STA** (Station) or **AP** (access point) mode.<br>
For `mode` argument use constants `network.STA_IF` or `network.AP_IF`.<br>
If `mode` argument is not given, it defaults to `network.STA_IF`.<br><br>
WiFi interface is **not** started (but it may be already started).<br>
It is necessary to execute  `wlan.active(True)` to start it.<br>
If the optional argument `active` is given and set to `True`, WiFi interface will be started, if not already started.<br><br>
If the WiFi was already started, the **mode** will **not** be changed to the requested one if it is different then the current mode.<br>
If you need to change the mode, stop the Wifi with `wlan.active(False)` first, then create the new instance with different mode.<br><br>

## Methods

### wlan.active([True|False])

Check the WiFi status if no argument is given.<br>
Returns `True` if WiFi is started, `False` if WiFi is not started.<br><br>
If `False` argument is given, stop the WiFi (it it was started) and free all used resources.<br>
Returns the new WiFi status.<br>
If the ftp and/or telnet services were started, they will be stopped.<br>
Always execute `wlan.active(False)` before changing WiFi operating mode (STA<->AP)<br><br>
If `True` argument is given, start the WiFi (if it was stopped).<br>
Returns the new WiFi status.<br>
The ftp and/or telnet services will **not** be started automatically (if they were stopped by `wlan.active(False)`).<br>

### wlan.isconnected()

If WiFi operates in **STA** mode:<br>
Returns `True` if WiFi interface is connected to AP **and** has walid IP address, otherwise returns `False`.<br><br>
If WiFi operates in **AP** mode:<br>
Returns `True` if WiFi interface is started **and** there is at least one station connected, otherwise returns `False`.<br><br>

### wlan.isactive()

If WiFi operates in **STA** mode:<br>
Returns `True` if WiFi interface is connected to AP **and** has walid IP address, otherwise returns `False`.<br><br>
If WiFi operates in **AP** mode:<br>
Returns `True` if WiFi interface is started in AP mode, otherwise returns `False`.<br><br>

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

### wlan.scan([hidden])

Only available if WiFi was started in **STA** mode.<br>
Scan WiFi network and return the list of available access points.<br>
If the _optional_ argument `hidden` is set to `True` the hidden access points (_not broadsasting SSID_) will also be scanned.<br>
Each list entry is a tuple with the following items:<br>
`(ssid, bssid, primary_chan, rssi, auth_mode, auth_mode_string, hidden)`<br>
<br>

### wlan.ifconfig([config])

Get or set TCP/IP adapter configuration.<br>
With no argument returns the current configuration as tuple `(ip_address, net_mask, gateway_ip, DNS_ip)`.<br>
If the `config` argument is given (as tuple `(ip_address, net_mask, gateway_ip, DNS_ip)`), set the configuration. Retruns `None`.<br>

### wlan.config(args)

Configure various WiFi parameters or get their values.<br>
The following parameters can be set/get:

| Argument   | Description |
|     -      |      -      |
| `mac`      | WiFi MAC address (BSSID), exactlly 6 bytes |
| `essid`    | Acces point SSID, **only in AP mode** |
| `hidden`   | Do not broadcast SSID if set to `true`, **only in AP mode** |
| `authmode` | Authentication mode, **only in AP mode**, use the following constants:<br> `network.AUTH_OPEN`, `network.AUTH_WEP`, `network.AUTH_WPA_PSK`,<br>`network.AUTH_WPA2_PSK`, `network.AUTH_WPA_WPA2_PSK` |
| `wifimode` | Get WiFi mode, STA or AP; **Get only** |
| `password` | Set password; **Set only**, **only in AP mode** |
| `channel`  | WiFi channel used, **only in AP mode** |
| `dhcp_hostname` | This device DHCP host name |

To **set** the parameter(s) use `wlan.config(arg=value [,arg1=value1 [, .... ]])` format, multiple arguments can be entered.<br>
To **get** the parameter use `wlan.config('arg')` format. Only one argument is allowed.<br>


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

***

<br>

**Example:**

```python
import machine, network, utime

# Define the WiFi events callback function
def wifi_cb(info):
    print("[WiFi] event: {} ({})".format(info[0], info[1]))
    if (info[2]):
        print("        info: {}".format(info[2]))

# Create WLAN instance in STA mode
sta_if = network.WLAN(network.STA_IF)
# Start the WiFi
sta_if.active(True)

# Set wifi event callback
sta_if.eventCB(wifi_cb)

# Connect to AP (provide correct SSID and password)
_ = sta_if.connect("mySSID", "myPassword")

>>> [WiFi] event: 2 (Station start)                                                                                                         
[WiFi] event: 4 (Station connected to AP)                                                                                                   
        info: {'ssid': 'LoBoInternet', 'channel': 11}                                                                                       
[WiFi] event: 7 (Station got IP from connected AP)                                                                                          
        info: {'ip': '192.168.0.16', 'changed': True}                                                                                       

# ---------------------------------------
# Deactivate and stop WiFi (station mode)
# ---------------------------------------
sta_if.eventCB(None)
sta_if.active(False)
>>> False

# Create new WLAN instance in AP mode and start WiFi
ap_if = network.WLAN(network.AP_IF, True)

# Register callback
ap_if.eventCB(wifi_cb)

# Change SSID
# If the WiFi was started, it will be stopped first, then started again
>>> ap_if.config(essid='ESP32_AP')
>>> [WiFi] event: 14 (Soft-AP stop)
[WiFi] event: 13 (Soft-AP start)

# When the station is connected to AP we get the callback message
>>> [WiFi] event: 15 (Station connected to soft-AP)
        info: {'mac': b"\x00'\x158i\xcc", 'aid': 1}

# When the station is disconnected from AP we get the callback message
>>> [WiFi] event: 16 (Station disconnected from ESP32 soft-AP)
        info: {'mac': b"\x00'\x158i\xcc", 'aid': 1}
```

<br>

***

## Classes

[Telnet server](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/telnetserver)<br>
[FTP server](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/ftpserver)<br>
[Mqtt server](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/mqtt)<br>
[mDNS server](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/mdns)<br>
[GSM-PPPoS support](https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/gsm)<br>
