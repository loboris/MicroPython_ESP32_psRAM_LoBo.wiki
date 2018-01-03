# **mDNS** Module

Multicast DNS (mDNS) is the protocol that creates a device-uniqueidentifier to register as a hostname via a multicast service on local networks.

Usage:

```python
import network

sta_if = network.WLAN(network.STA_IF)
sta_if.active(True)
sta_if.connect("WiFi_SSID", "WiFi_password")
tmo = 50
while not sta_if.isconnected():
    utime.sleep_ms(100)
    tmo -= 1
    if tmo == 0:
        break

if sta_if.isconnected():
    mdns = network.mDNS(sta_if)
    _ = mdns.start("mPy","MicroPython with mDNS")
    _ = mdns.addService('_ftp', '_tcp', 21, "MicroPython", ("board=ESP32", "service=mPy FTP File transfer", "passive=True"))
    _ = mdns.addService('_telnet', '_tcp', 23, "MicroPython", ("board=ESP32", "service=mPy Telnet REPL"))
    _ = mdns.addService('_http', '_tcp', 80, "MicroPython", ("board=ESP32", "service=mPy Web server"))

```

## Create mDNS instance

### mdns = network.mDNS(wifi_if)

*wifi_if* is the network.WLAN object (network.STA_IF or network.AP_IF)


## Methods

### start(name, instance)

**name** string, server host name<br>
**instance** string, mDNS instance description<br>

Returns True on success, False on fail.

After the mdns is started, the MicroPython host will be visible in local network as **name.local**


### stop()

stop the mdns server, free the resources

Returns True on success, False on fail.


### addService(service, protocol, port, instance, txdata)

Add service to mdns server.

**service** string, service type, use names like '_http', '_ftp', _telnet', '_mytcp'<br>
**protocol** string, protocol type, '_tcp' or '_udp'<br>
**port** integer, the port on which the service runs<br>
**instance** string, service instance name<br>
**txdata** *optional*, string or tuple of strings (max 8 items), describe the service characteristics

Returns True on success, False on fail.


### removeService(service, protocol, port, instance, txdata)

Remove the previously added service from mdns server.

**service** string, service type<br>
**protocol** string, protocol type<br>

Returns True on success, False on fail.


### queryHost(hostname)

Query the IP address of the LAN host **hostname**.

**hostname** string, host name to query

Returns list of tuples containing IPv4 and IPv6 addresses as strings.


### queryService(servise, protocol)

Query the service info from hosts on LAN.

**service** string, service type<br>
**protocol** string, protocol type<br>

Returns list of tuples containing services information:

`(hostname, instance, IPv4_string, IPv6_string, port, txdata)`

