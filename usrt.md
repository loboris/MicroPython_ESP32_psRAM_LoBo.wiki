# **machine** Module

## Class **UART**

> An Universal Asynchronous Receiver/Transmitter (UART) is a component known to handle the timing requirements for a variety of widely-adapted protocols (RS232, RS485, RS422, …).<br> An UART provides a widely adopted and cheap method to realize full-duplex data exchange among different devices.<br>
There are three UART controllers available on the ESP32 chip. They are compatible with UART-enabled devices from various manufacturers. All UART controllers integrated in the ESP32 feature an identical set of registers for ease of programming and flexibility. In this documentation, these controllers are referred to as UART0, UART1, and UART2.

UART0 is used for serial REPL and, at the moment, is not available in this class.

<br><br>

## Create uart instance

## uart = machine.UART(uart_num, tx=pin, rx=pin [,args])

Creates the UART instance.<br>
`uart_num` is mandatory, the ESP32 UART, `1` or `2`<br>
`tx`, `rx` pins used for TX & RX<br>
Other arguments are optional and have the same meaning as in `uart.init()` method.

<br><br>

## Methods
<br><br>


## uart.init(baudrate, bits, parity, stop, tx, rx, rts, cts, timeout, buffer_size, lineend)

All arguments are optional and must be entered as **kw** arguments (arg=`value`)

| Argument | Description |
| - | - |
| baudrate | The baudrate to be used for this uart; default: `115200` |
| bits | Number of bits transfered, 5 - 8; default: `8` |
| parity | Parity generation:<br>`None` no parity, `0` Odd, `1` Even; default: `no parity` |
| stop | Number of stop bits:<br>`1` one stop bit, `2` two stop bits, `3` 1.5 stop bits; default: `1` |
| tx | TX pin; no defaults |
| rx | RX pin; no defaults |
| cts | CTS pin; default: `not used` |
| rts | RTS pin; default: `not used` |
| timeout | Timeout for uart read operations; default: `0` |
| buffer_size | Size of the receive buffer in bytes. Range: 512 - 8192; default `512`<br>Used only when creating the UART instance, ignored in `init()` |
| lineend | line end string for `readln()` method, 2 character max; default: `'\r\n'`<br>Usually set to `'\r\n'`, `'\n\r'`, `'\r'` or `'\n'`, but other values can be used for special purposes |