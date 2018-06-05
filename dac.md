# **machine** Module

## Class **DAC**

---

> ESP32 has two 8-bit DAC (digital to analog converter) channels, connected to GPIO25 (Channel 1) and GPIO26 (Channel 2).<br>
The DAC driver allows these channels to be set to arbitrary voltages.<br
The DAC channels can also be driven with DMA-style written sample data, via the I2S driver when using the “built-in DAC mode”.

***

<br>

This class includes full support for using ESP32 **DAC** peripheral.<br>

**ESP32 DAC output voltage range is 0-Vdd (3.3 V), the resolution is 8-bits**

---

## Create the DAC instance object

<br>

### `dac = machine.DAC(pin)`

**`pin`** argument defines the gpio which will will be used as dac output.<br>
Only GPIOs **25** and **26** can be used as DAC outputs.<br>
The `pin` argument can be given as pin number (integer) or the `machine.Pin` object.

```python
>>> import machine
>>> dac=machine.DAC(25)
>>> dac
DAC(Pin(25), channel: 1)
>>> 
```

<br>

## Methods

<br>

## `dac.write(value)`

Set the DAC value. Valid range is: 0 - 255<br>
The value of 255 sets the voltage on dac pin to 3.3 V

<br>

## `dac.waveform(freq, type [,duration=0] [,scale=0] [,offset=0] [,invert=2])`

Generate the waveform on the dac output<br>

| Arg | Description |
| - | - |
| `freq` | the waveform frequency; valid range:<br>16-32000 Hz for sine wave<br>500-32000 Hz for noise<br>170 - 3600 Hz for triangle<br>170 - 7200 Hz for ramp and sawtooth |
| `type` | the waveform type, use one of the defined constants:<br> `SINE`, `TRIANGLE`, `RAMP`, `SAWTOOTH` and `NOISE` |
| `duration` | _optional_, is given, waits for `duration` ms and stops the waveform |
| `scale` | _optional_, only valid for sine wave; range: 0-3; scale the output voltage by 2^`scale` |
| `offset` | _optional_, only valid for sine wave; range: 0-255; ofset the output voltage by `offset` value |
| `invert` | _optional_, only valid for sine wave; range: 0-3; invert the half-cycle of the sine wave |

<br>

## `dac.beep(freq, duration [,scale=0])`

Generate the sine wave _beep_ on the dac output<br>

| Arg | Description |
| - | - |
| `freq` | fequency; valid range:<br>16-32000 Hz |
| `duration` | the duration of the _beep_ in ms |
| `scale` | _optional_; range: 0-3; scale the output voltage by 2^`scale` |

