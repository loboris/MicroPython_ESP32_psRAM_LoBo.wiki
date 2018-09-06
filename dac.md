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

### `dac.deinit()`

Deinitialize the dac object, free the pin used.

<br>

### `dac.write(value)`

Set the DAC value. Valid range is: 0 - 255<br>
The value of 255 sets the voltage on dac pin to 3.3 V

<br>

### `dac.waveform(freq, type [,duration=0] [,scale=0] [,offset=0] [,invert=2])`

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

### `dac.beep(freq, duration [,scale=0])`

Generate the sine wave _beep_ on the dac output<br>

| Arg | Description |
| - | - |
| `freq` | fequency; valid range:<br>16-32000 Hz |
| `duration` | the duration of the _beep_ in ms |
| `scale` | _optional_; range: 0-3; scale the output voltage by 2^`scale` |

<br>

### `dac.write_timed(data, samplerate [,mode=machine.DAC.NORMAL] [,wait=False])`

Output the values on dac pin from **array** or **file** using ESP32 **I2S** peripheral<br>
The data in array or file must be 8-bit DAC values<br>
The data from array or file obtained with `machine.ADC.read_timed()` can be used.

| Arg | Description |
| - | - |
| `data` | array object or filename<br>If an **array object** is given, write data from **array** object<br>The array object can be **array** of type `'B'`, or `bytearray`<br>If the **filename** is given, the datafrom the file will be output |
| `samplerate` | the sample rate at which the data will be output<br>valid range: 5000 - 500000 Hz |
| `mode` | _optional_, default: `machine.DAC.NORMAL`; if set to `machine.DAC.CIRCULAR` the data from array or file will be repeated indefinitely (or until stopped) |
| `wait` | _optional_, default: `False`; if set to `True` waits for data output to finish |

<br>

### `dac.write_buffer(data, freq [,mode=machine.DAC.NORMAL] [,wait=False])`

Output the values on dac pin from **array** using timer<br>
The data in array or file must be 8-bit DAC values<br>
The data from an array obtained with `machine.ADC.collect()` can be used.

| Arg | Description |
| - | - |
| `data` | array object of type `'B'` |
| `freq` | float; the frequency at which the data will be output<br>valid range: 0.001 - 18000 Hz |
| `mode` | _optional_, default: `machine.DAC.NORMAL`; if set to `machine.DAC.CIRCULAR` the data from array will be repeated indefinitely (or until stopped).<br>Some 'cliks' can be expected when playing continuously if the first value differs from the last one. |
| `wait` | _optional_, default: `False`; if set to `True` waits for data output to finish |

<br>

### `dac.wavplay(wavfile, [,correct])`

Plays the WAV file on dac pin<br>
Only PCM, 8-bit mono WAV files with sample rate >= 22000 can be played<br>

If the optional argument `correct` is given, the sample rate is corrected by `correct` factor.<br>
The allowed range is: -8.0 - +8.0 (float values can be entered).

<br>

### `dac.stopwave()`

Stops the background proces started by `dac.waveform()`, `dac.write_timed()` or `dac.wavplay()` function.

<br>

### `dac.freq()`

Changes the frequency of the background waveform proces started by `dac.waveform()` function.

