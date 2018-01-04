# **machine** Module

## Class **ADC**

---

This class includes full support for using ESP32 **ADC** peripheral<br>
Functions are added to set the attenuation and to calibrate the ADC.

ESP32 ADC input voltage range depends on attenuation setting.

| Attenuation | Voltage range |
| - | - |
| 0 dB | 1.1 V |
| 2.5 dB | 1.5 V |
| 6 dB | 2.2 V |
| 11 dB | 3.9 V |

---

## Create the adc instance object

`adc = machine.ADC(pin)`

**pin** argument defines the gpio which will will be used as adc input.<br>
It can be given as **integer** pin number, or **machine.Pin(n)** object.<br>
Only GPIOs **32-39** can be used as ADC inputs.<br>
Use `machine.ADC.HALL` constant to select ESP32 Hall sensor as input.<br>
If Hall sensor is used, gpio#**36** and gpio#**39** cannot be used as adc inputs at the same time.<br>

Initially, the attenuation is set to 0 dB, and resolution to 12 bits.

```python
import machine
adc=machine.ADC(36)
adc
# prints: ADC(Pin(36): width=12 bits, atten=0dB (1.1V), Vref=1100 mV)
```


## adc.atten(value)

Set the attenuation value.

The following attenuation constants can be used for **value**:<br>
`ATTN_0DB` - attenuation 0 dB (range: 0 - 1.1 V)<br>
`ATTN_2_5DB` - attenuation 2.5 dB (range 0 - 1.5 V)<br>
`ATTN_6DB` - attenuation 6 dB (range: 0 - 2.5 V)<br>
`ATTN_11DB` - attenuation 11 dB (range: 0 - 3.9 V'<br>

```python
adc.atten(adc.ATTN_11DB)
adc
# prints: ADC(Pin(36): width=12 bits, atten=11dB (3.9V), Vref=1100 mV)
```


## adc.width(value)

Configure ADC capture width..

The following constants can be used for **value**:<br>
`WIDTH_9BIT` - capture width is 9Bit<br>
`WIDTH_10BIT` - capture width is 10Bit<br>
`WIDTH_11BIT` - capture width is 11Bit<br>
`WIDTH_12BIT` - capture width is 12Bit<br>

```python
adc.width(adc.WIDTH_10BIT)
adc
# prints: ADC(Pin(36): width=10 bits, atten=11dB (3.9V), Vref=1100 mV)
```


## machine.ADC.vref([vref=mv] [,] [vref_topin=pin])

Get or set ADC refference voltage and/or reference output pin.

> The gain and offset factors of an ESP32 module's ADC are calculated using the reference voltage and the Gain and Offset curves provided in the lookup tables.<br>
> Nominal voltage refernce is 1100 mV, and can be adjusted to compensate for ESP32 chip differences.<br>
> The reference voltage can be set to any value in range 1000 ~ 1200 mV.<br>
> The internal ESP32 reference can be routed to gpio to be measured and the value used to set the reference voltage for the specific ESP32 chip.

To route the reference voltage to the gpio set the argument **vref_topin** to the gpio pin number to be used as output.<br>
Valid gpios are only **25**, **26** and **27**.

Returns tuple containing the current refference voltage in mV and selected output pin.<br>

```python
# Get the reference voltage
machine.ADC.vref()
(1100, 0)
# Route the internal reference voltage to GPIO#25
machine.ADC.vref(vref_topin=25)
# You can now measure the voltage on GPIO#25 with the voltmeter

# Set the reference voltage to measured value in mV
# This value will be used to get more precise readings
machine.ADC.vref(vref=1096)
(1096, 0)
```

## adc.read()

Read the ADC value as voltage (in **mV**)

Calibrated read is used.<br>
For hall sensor readings, the raw value is returned.

## adc.readraw()

Read the raw ADC value as integer value in a range 0 ~ 2^width-1


