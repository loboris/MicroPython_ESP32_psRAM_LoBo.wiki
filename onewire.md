## Editing in progress...

# **machine** Module

## Class **Onewire**

This class includes full support for Onewire devices using the ESP32 **RMT** peripheral to achieve very precise timing<br>

> 1-Wire is a device communications bus system designed by Dallas Semiconductor Corp. that provides low-speed data, signaling, and power over a single conductor.<br>
> 1-Wire is similar in concept to I²C, but with lower data rates and longer range. It is typically used to communicate with small inexpensive devices such as digital thermometers and weather instruments. A network of 1-Wire devices with an associated master device is called a MicroLAN.<br>
> One distinctive feature of the bus is the possibility of using only two wires: data and ground. To accomplish this, 1-Wire devices include an 800 pF capacitor to store charge, and to power the device during periods when the data line is active.<br>


## Connecting 1-wire device.

| ESP32 | Device |
| - | - |
| any ouput capable port<br>External pull-up resistor (1K - 4.7K)<br> to +3.3V is needed | D (data pin) |
| GND | GND |
| +3.3V | Vdd (optional) |

The 1-wire devices can be connected in two power modes:
* **Normal power**, +3.3V is connected to the device's Vdd pin<br>![Normal Power](images/DS18B20_normal_power.jpg)
* **Parasite power**, device's Vdd pin is connected to the GND pin, the needed power is supplied by the data pin<br>![Parasite power](images/DS18B20_parasite_power.jpg)
* The used Power mode is detected automatically by the driver
* All devices connected to the same 1-wire bus must operate in the same mode


---

## Create the Onewire instance object

### `ow = machine.Onewire(pin)`

The new 1-wire bus is created on ESP32 gpio `pin`.<br>
The bus is scanned for attached devices.

```python
>>> import machine
>>> 
>>> ow = machine.Onewire(25)
>>> ow
Onewire(Pin=25, RMTChannels=7&6, Devices=2, Used=0)
```
<br>

## Methods

### `ow.deinit()`

Deinitialize the 1-wire bus and free the used resources.

<br>

### `ow.scan([asnum])`

Scan 1-wire bus for attached devices.

Returns the tuple of detected devices ROM codes.

Optional `asnum` argument defines the format of the rom code returned.<br>
If `False` (default), the rom code is returned as hex string.<br>
If `True`, the rom code is returned as tuple: `(family_code, serial_number, crc)`

```python
>>> ow.scan()
('6e000000c86a8e28', '02000000c82a8928')
>>> ow.scan(True)
((40, 13134478, 110), (40, 13118089, 2))
```

### `ow.search([asnum])`

Same as **`ow.scan`**.

<br>

### `ow.rom_code(dev)`

Return the ROM code of the device `dev` as hex string.

```python
>>> ow.rom_code(0)
'6e000000c86a8e28'
```

<br>

### `ow.crc8(buf)`

Returns the **crc8** checksum byte for the `buf` argument

```python
>>> ow.crc8('123456abcdef')
12
>>> buf = bytearray([0x11,0x12,0x13,0x67,0xf7])
>>> ow.crc8(buf)
227
```

<br>

> The following low-lewel methods can be used<br>to implement Python drivers for various 1-wire devices.

### `ow.readbyte()`

Read one byte from the 1-wire device.

### `ow.writebyte(val)`

write one byte `val` to the 1-wire device.

### `ow.readbytes(len)`

Read `len` bytes from the 1-wire device.<br>
Returns string of read bytes.

### `ow.writebytes(buf)`

Write multiple bytes to 1-wire device from string or bytearray `buf`.

