## Editing in progress...

# **machine** Module

## Class **I2C**

---

This class includes full support for using ESP32 **I2C** peripheral<br>
Both master and slave modes are supported.

---

<br>

## Create the I2C instance object

### `i2c = machine.I2C(id, mode, speed, sda, scl, slave_addr, slave_bufflen)`

| Argument | Description |
| - | - |
| `id` | The hardware I2C peripheral ID; `0` or `1` can be used<br>Default: `0` |
| `mode` | I2C interface mode; **master** or **slave**<br>Use the constants `machine.I2C.MASTER` or `machine.I2C.SLAVE`<br>Default: master |
| `speed`<br>`freq` | I2C clock frequency in Hz<br>Default: 100000 |
| `sda` | I2C **sda** pin; can be given as integer gpio number or Pin object |
| `scl` | I2C **scl** pin; can be given as integer gpio number or Pin object |
| `slave_address` | I2C slave address to be assigned to this i2c interface.<br>Only used if **SLAVE** mode is selected<br> 7-bit address, do not use reserved adresses `0x00-0x07` & `0x78-0x7F`
<br>Default: 32 (0x20) |
| `slave_bufflen` | Size of slave buffer used for master<->slave comunication in bytes;<br>Range: 256 - 4096<br>Default: 256<br>Only used if **SLAVE** mode is selected |

Only `sda` and `scl` are required, all the others are optional and will be set to the default values if not given.
<br>

```python
i2c = machine.I2C(0, sda=21, scl=22)
si2c = machine.I2C(1, mode=machine.I2C.SLAVE, sda=25, scl=26, slave_bufflen=512)
```
<br><br>

### `i2c.deinit()`

Deinitialize the I2C object, free all used resources.
<br><br>

### `i2c.scan()`

Scan for i2c devices on I2C bus.<br>
Returns the list of detected addresses.<br>
Can only be used in **master** mode.
<br><br>

### `į2c.readfrom(addr, nbytes)`

Read `nbytes` bytes from i2c device with address `addr`.<br>
Bytearray of read bytes is returned.<br>
Can only be used in **master** mode.
<br><br>

### `į2c.readfrom_into(addr, buf)`

Read from i2c device with address `addr` into buffer object `buf`.<br>
Size of `buf` bytes are read.<br>
Can only be used in **master** mode.
<br><br>

### `i2c.writeto(addr, buf [,stop=True])`

Write the content of the buffer object `buf` to the i2c device with address `adr`<br>
If optional `stop` argument is set to `False`, the stop signal is not issued.<br>
Can only be used in **master** mode.
<br><br>

### `į2c.readfrom_mem(addr, memaddr, n, adrlen, stop)`

| Argument | Description |
| - | - |
| `addr` | i2c device address |
| `memaddr` | memory address to be wtitten before read |
| `n` | number of bytes to read |
| `adrlen` | optional; number of addres bytes to write, `1` - `4`<br>If not given, number of bytes to send is determined from the `memaddr` value |
| `stop` | optional; Default: `True`<br>If `True`, **stop** signal is issued after address write<br>If `False`, **repeated start** signal is issued after address write |

Write the address to the i2c device with address `addr`, then read `n` bytes from it.<br>
Bytearray of read bytes is returned.<br>
Can only be used in **master** mode.
<br><br>

### `į2c.readfrom_mem_into(addr, memaddr, buf, adrlen, stop)`

| Argument | Description |
| - | - |
| `addr` | i2c device address |
| `memaddr` | memory address to be wtitten before read |
| `buf` | Buffer object to read into |
| `adrlen` | optional; number of addres bytes to write, `1` - `4`<br>If not given, number of bytes to send is determined from the `memaddr` value |
| `stop` | optional; Default: `True`<br>If `True`, **stop** signal is issued after address write<br>If `False`, **repeated start** signal is issued after address write |

Write the address to the i2c device with address `addr`, then read from itinto buffer object `buf`.<br>
Size of `buf` bytes are read.<br>
Can only be used in **master** mode.
<br><br>

### `i2c.writeto_mem(addr, memaddr, buf, adrlen)`

| Argument | Description |
| - | - |
| `addr` | i2c device address |
| `memaddr` | memory address to be wtitten before read |
| `buf` | Buffer object to write from |
| `adrlen` | optional; number of addres bytes to write, `1` - `4`<br>If not given, number of bytes to send is determined from the `memaddr` value |

Write the address to the i2c device with address `addr`, then write the content of the buffer object `buf` to the device<br>
Can only be used in **master** mode.
<br><br>

