# **_thread** Module

**Python functions can run in a thread.**<br>

It means the function execution runs in a ESP32 FreeRTOS task separate from the main MicroPython thread and apears as running in *background*.

## Features

* Maximum number of threads that can be started is defined via **menuconfig**. As each thread needs some memory (for stack), creating large amount of threads can couse *stack overflow*.
* The thread function can be any object of type **function** (defined with **def**) or **bound_method** (defined as class method).<br>The function can accept arguments, both positional and kw, which must be matched in `_thread.start_new_thread`
* Thread function is usualy defined as infinite loop. See the **thread function template** for more details.
* Threads can be **created**, **suspended** (paused), **resumed** and **stopped**.
* Threads can **comunicate** with each other or the main thread (REPL) using **notifications** and **messages**.<br>The **notifications** can also be used for inter-thread **synchronization**.
* Threads can be **locked**/**unlocked** to enable safe access the **shared resources** or to enable the execution of part of the code with **maximum performance**
* Thread **terminates** when the thread function is finished, the **return** is executed in the thread function or on **exception** in the thread function.
* If the thread function runs periodically, it is recomended to use `utime.sleep`, `utime.sleep_ms` or `_thread.wait` functions.<br>While those function are executed, **no** CPU or MicroPython **resources are used**, the waiting is handled on FreeRTOS level.
<br><br>

## Methods
<br>

### `_thread.start_new_thread(th_name, th_func, args [, kwargs])`

Start a new thread and return its identifier.<br>
The returned thread ID is used with most methods to access the created thread.<br>

| Argument  | Description |
| - | - |
| **`th_name`** | string, used to describe the thread |
| **`th_func`** | MicroPython object of type **function** (defined with **def**) or **bound_method** (defined as class method).<br>This is the main thread function which usualy runs  in infinite loop. See the _thread function template_ for more details. |
| **`args`** | the thread positional arguments given as tuple of objects.<br>If the thread function requires no arguments, an empty tuple must be given - **()**<br> |
| **`kwargs`** | **optional**; if used, must be given as dictionary of keyword arguments |

```python
npth =_thread.start_new_thread("Neopixel", thrainbow, ())
bmeth =_thread.start_new_thread("BME280", bmerun, (60,))
testth = _thread.start_new_thread("Test", thread_entry, (10, 20), {'a2': 0, 'a3': 1})
```
<br>

### `_thread.stack_size([size])`

If executed without arguments returns the thread stack size (in bytes) used when creating new threads.<br>
The optional **`size`** argument specifies the stack size to be used for subsequently created threads.<br>

The maximum stack size used by the thread can be checked with `_thread.list()`
```python
_thread.stack_size(10*1024)
testth = _thread.start_new_thread("Test",thread_entry, (10, 20), {'a2': 0, 'a3': 1})
```
<br>

### `_thread.allowsuspend(True | False)`

The default behavior of the thread after it is created is to **not allow** to be suspended.<br>
This method can be used to explicitly allow the thread suspension.<br>
**The method must be called from the thread function**.
<br>

### `_thread.suspend(th_id)`

Suspend the execution of the thread **`th_id`** function on **FreeRTOS level**.


### `_thread.resume(th_id`)

Resume the execution of the thread **`th_id`** function previously suspended with `_thread.suspend()` on **FreeRTOS level**.


### `_thread.stop(th_id)`

Terminate the thread **`th_id`**, free all allocated memory.<br>
> The thread function must handle **`_thread.EXIT`** notification<br>See the thread function **template**.

<br>


### `_thread.getThreadName(th_id)`

Get the name of the thread with ID **`th_id`**.
<br><br>


### `_thread.getSelfName()`

Get the name of the thread executing this method.<br>
**The method must be called from the thread function**.
<br><br>


### `_thread.getReplID()`

Get the thread ID of the main (REPL) thread.<br>
Can be used to send notifications/messages to the main thread.<br>
**The method must be called from the thread function**.
<br><br>


### `_thread.wait([timeout])`

Suspend the execution of the thread function until some **notification** is received or **`timeout`** expires.<br>
If the optional argument **`timeout`** is not given, the function will wait **indefinitely**.<br>
Returns integer **>0** (the notification value) if the notification was received while waiting or **0** on timeout.<br>
**The method must be called from the thread function**.
<br><br>


### `_thread.getnotification()`

Check if any notification was sent to the thread executing this method.<br>
Returns integer **>0** (the notification value) if there was pending notification or **0** if not.<br>
**The method must be called from the thread function**.
<br><br>


### `_thread.getmsg()`

Check if any message was sent to the thread executing this method.<br>
Returns 3-items tuple: **`(message_type, sender_ID, message)`**<br>
`message_type` = 0 -> `message` = `None`<br>
`message_type` = 1 -> `message` type is `integer`<br>
`message_type` = 2 -> `message` type is `string`

**The method must be called from the thread function**.
<br><br>


### `_thread.notify(th_id, value)`

Send notification to the thread with id **`th_id`**.<br>
Value range: `0` < **`value`** < `65536` .<br>
Constants `_thread.PAUSE`, `_thread.SUSPEND`, `_thread.RESUME`, `_thread.STOP`, `_thread.EXIT` can be used for system notifications.
<br><br>


### `_thread.sendmsg(th_id, msg)`

Send message to the thread with id **`th_id`**.<br>

**`msg`** argument can be integer or string.
<br><br>


### `_thread.lock()`

**Lock** the thread execution to the calling thread.<br>
**Must always be executed in combination with `_thread.unlock()`**.

During the execution of code between `_thread.lock()` and `_thread.unlock()`, all other threads **will not execute**.<br>
That way, the maximum performance can be achieved for some limited time.<br>
Running the code between `_thread.lock()` and `_thread.unlock()` can also be used when accessing some **shared resources**, e.g. the **global variables**.
<br><br>

### `_thread.unlock()`

**UnLock** the thread after **`_thread.lock()`** and allow other threads to execute.<br>
**`_thread.lock()` and `_thread.unlock()` must always be used in pairs.**
<br><br>

### `_thread.replAcceptMsg([flag])`

Returns **`True`** if the main thread (REPL) is allowed to accept messages.<br>
If executed from the **main thread**, optional **`flag`** argument (`True` | `False`) can be given to allow/dissallow accepting messages in the main thread.
<br><br>


### `_thread.status(th_id)`

Returns the thread status code:<br>
Running: **`_thread.RUNNING`** (0)<br>
Suspended: **`_thread.SUSPENDED`** (1)<br>
Waiting: **`_thread.WAITING`** (2)<br>
Terminated: **`_thread.TERMINATED`** (-1)
<br><br>

### `_thread.list([print])`

Print the status of all created threads.<br>
If the optional **`print`** argument is set to `False`, returns the tuple with created threads information:<br>
(**`th_id`**, **`type`**, **`name`**, **`state`**, **`stack_size`**, **`max_stack_used`**)

```python
>>> _thread.list()                                                                                                                          
ID=1073586276, Name: THRD#2, State: waiting, Stack=4096, MaxUsed=948, Type: PYTHON                                                          
ID=1073581228, Name: THRD#1, State: waiting, Stack=4096, MaxUsed=956, Type: PYTHON                                                          
ID=1073447944, Name: MainThread, State: running, Stack=20480, MaxUsed=2616, Type: MAIN                                                      
>>> _thread.list(False)                                                                                                                     
((1073586276, 2, 'THRD#2', 2, 4096, 948), (1073581228, 2, 'THRD#1', 2, 4096, 956), (1073447944, 1, 'MainThread', 0, 20480, 2616))           
>>> 
```
<br><br>

## Constants

### For use in thread notification functions:

`_thread.PAUSE`, `_thread.SUSPEND`, `_thread.RESUME`, `_thread.STOP`, `_thread.EXIT`

### For use in thread status:

`_thread.RUNNING`, `_thread.SUSPENDED`, `_thread.WAITING`, `_thread.TERMINATED`
<br><br>


## Recommended thread function template
```python
def th_func(arg):
    #print("TH_FUNC: started")
    # ------------------------------------------------------------
    # Allow suspending this thread from other threads using
    # _thread.suspend(th_id) / _thread.resume(th_id) functions.
    # If not set, the thread connot be suspended.
    # Still, "soft" suspend handling via notifications can be used
    # ------------------------------------------------------------
    _thread.allowsuspend(True)

    # ---------------------------------------------
    # Thread function usually runs in infinite loop
    # ---------------------------------------------
    while True:
        # ================================================
        # It is recommended to handle thread notifications
        # ================================================
        ntf = _thread.getnotification()
        if ntf:
            # some notification received
            if ntf == _thread.EXIT:
                # -------------------------------------------------
                # Return from thread function terminates the thread
                # -------------------------------------------------
                #print("TH_FUNC: terminated")
                return
            elif ntf == _thread.SUSPEND:
                # -------------------------------------------------------------------
                # The thread can be suspended using _thread.suspend(th_id) function,
                # but sometimes it is more convenient to implement the "soft" suspend
                # -------------------------------------------------------------------
                #print("TH_FUNC: suspended")
                # wait for RESUME notification indefinitely, some other thread must
                # send the resume notification: _thread.notify(th_id, _thread.RESUME)
                while _thread.wait() != _thread.RESUME:
                    pass
            # ---------------------------------------------
            # Handle the application specific notifications
            # ---------------------------------------------
            elif ntf == 1234:
                # Your notification handling code
                pass
            else:
                # -----------------------------
                # Default notification handling
                # -----------------------------
                pass

        # ----------------------------------
        # Put your thread function code here
        # ----------------------------------
        x1 = 23.45

        # ---------------------------------------------------------------------------
        # Thread function execution can be suspended until a notification is received
        # Without argument '_thread.wait' will wait for notification indefinitely
        # If the timeout argument is given, the function will return even if
        # no notification is received after the timeout expires with result 'None'
        # ---------------------------------------------------------------------------
        ntf = _thread.wait(30000)
        if ntf:
            # --------------------------------------------
            # Check if terminate notification was received
            # --------------------------------------------
            if ntf == _thread.EXIT:
                return
            #print("TH_FUNC: Notification received: ", ntf)

            # ---------------------------------------------
            # Execute some code based on notification value
            # ---------------------------------------------
            if ntf == 77:
                print("Notification 77 received"
            elif ntf == 8888:
                myvar += 100
        else:
            # ---------------------------------
            # Execute some code on wait timeout
            # ---------------------------------
            print("TH_FUNC: Wait notification timeout")

        # ---------------------------------------------------------------
        # - Using sleep in thread function                              -
        # ---------------------------------------------------------------
        # 'utime.sleep(sec, True)' & 'utime.sleep_ms(ms, True)' functions returns the
        # actual ellapsed sleep time. The sleep will be interrupted if
        # a notification is received and the returned value will be less
        # than the requested one
        # ---------------------------------------------------------------
        # Example:
        print("TH_FUNC: Loop started")
        for i in range(0, 5):
            print("TH_FUNC: Loop no:", i)
            sleep_time = utime.sleep_ms(10000, True)
            if sleep_time < 10000:
                # Notification received while sleeping 
                print("TH_FUNC: Notification while sleeping", st)
                # Sleep for the remaining interval if needed
                utime.sleep_ms(10000 - sleep_time)
        print("TH_FUNC: Loop ended")

        # ===================================================================================
        # Handle inter thread message
        # Sender thread ID, message type (string or integer) and message itself are available
        # ===================================================================================
        typ, sender, msg = _thread.getmsg()
        if msg:
            # -------------------------------------
            # message received from 'sender' thread
            # -------------------------------------

            # Reply to sender, we can analyze the message first
            _thread.sendmsg(sender, "[%s] Hi %s, received your message." % (_thread.getSelfName(), _thread.getThreadName(sender)))

            # We can inform the main MicroPython thread (REPL) about received message
            _thread.sendmsg(_thread.getReplID(), "[%s] Received message from '%s'\n'%s'" % (_thread.getSelfName(), _thread.getThreadName(sender), msg))
```

## Example:
```python
import machine, _thread, time
import micropython, gc
import bme280

# Setup the LED pins
bled    = machine.Pin(4, mode=machine.Pin.OUT)
#rled    = machine.Pin(0, mode=machine.Pin.OUT)
#gled    = machine.Pin(2, mode=machine.Pin.OUT)

bled.value(0)
#gled.value(0)
#rled.value(0)

# Setup I2C to be used with BME280 sensor
i2c=machine.I2C(scl=machine.Pin(26),sda=machine.Pin(25),speed=400000)
# Initialize BME280
bme=bme280.BME280(i2c=i2c)

# Define LED thread function
#---------------------------
def rgbled(n=200, led=bled):
    notif_exit = 4718
    notif_replay = 2
    notif_count = 3
    x = 0
    _thread.allowsuspend(True)
    while True:
        led.value(1)
        time.sleep_ms(n)
        led.value(0)
        x = x + 1

        t = 10
        while t > 0:
            notif = _thread.getnotification()
            if notif == notif_exit:
                _thread.sendmsg(_thread.getReplID(), "[%s] Exiting" % (_thread.getSelfName()))
                return
            elif notif == notif_replay:
                _thread.sendmsg(_thread.getReplID(), "[%s] I've been notified" % (_thread.getSelfName()))
            elif notif == notif_count:
                _thread.sendmsg(_thread.getReplID(), "[%s] Run counter = %u" % (_thread.getSelfName(), x))
            elif notif == 777:
                _thread.sendmsg(_thread.getReplID(), "[%s] Forced EXCEPTION" % (_thread.getSelfName()))
                time.sleep_ms(1000)
                zz = 234 / 0
            elif notif != 0:
                _thread.sendmsg(_thread.getReplID(), "[%s] Got unknown notification: %u" % (_thread.getSelfName(), notif))

            typ, sender, msg = _thread.getmsg()
            if msg:
                _thread.sendmsg(_thread.getReplID(), "[%s] Message from '%s'\n'%s'" % (_thread.getSelfName(), _thread.getThreadName(sender), msg))
            time.sleep_ms(100)
            t = t - 1
        gc.collect()

# For LED thread we don't need more than 3K stack
_ = _thread.stack_size(3*1024)
# Start LED thread
#rth=_thread.start_new_thread("R_Led", rgbled, (100, rled))

time.sleep_ms(500)
#gth=_thread.start_new_thread("G_Led", rgbled, (250, gled))
bth=_thread.start_new_thread("B_Led", rgbled, (100, bled))

# Function to generate BME280 values string
#---------------
def bmevalues():
    t, p, h = bme.read_compensated_data()

    p = p // 256
    pi = p // 100
    pd = p - pi * 100

    hi = h // 1024
    hd = h * 100 // 1024 - hi * 100
    #return "[{}] T={0:1g}C  ".format(time.strftime("%H:%M:%S",time.localtime()), round(t / 100,1)) + "P={}.{:02d}hPa  ".format(pi, pd) + "H={}.{:01d}%".format(hi, hd)
    return "[{}] T={}C  ".format(time.strftime("%H:%M:%S",time.localtime()), t / 100) + "P={}.{:02d}hPa  ".format(pi, pd) + "H={}.{:02d}%".format(hi, hd)

# Define BME280 thread function
#-----------------------
def bmerun(interval=60):
    _thread.allowsuspend(True)
    sendmsg = True
    send_time = time.time() + interval
    while True:
        while time.time() < send_time:
            notif = _thread.getnotification()
            if notif == 10002:
                _thread.sendmsg(_thread.getReplID(), bmevalues())
            elif notif == 10004:
                sendmsg = False
            elif notif == 10006:
                sendmsg = True
            elif (notif <= 3600) and (notif >= 10):
                interval = notif
                send_time = time.time() + interval
                _thread.sendmsg(_thread.getReplID(), "Interval set to {} seconds".format(interval))
                
            time.sleep_ms(100)
        send_time = send_time + interval
        if sendmsg:
            _thread.sendmsg(_thread.getReplID(), bmevalues())

# 3K is enough for BME280 thread
_ = _thread.stack_size(3*1024)
# start the BME280 thread
bmeth=_thread.start_new_thread("BME280", bmerun, (60,))

# === In the 3rd thread we will run Neopixels rainbow demo ===

num_np = 144
np=machine.Neopixel(machine.Pin(21), num_np)

def rainbow(pos=1, bri=0.02):
    dHue = 360*3/num_np
    for i in range(1, num_np):
        hue = (dHue * (pos+i)) % 360;
        np.setHSB(i, hue, 1.0, bri, 1, False)
    np.show()

# DEfine Neopixels thread function
#-----------------
def thrainbow_py():
    pos = 0
    bri = 0.02
    while True:
        for i in range(0, num_np):
            dHue = 360.0/num_np * (pos+i);
            hue = dHue % 360;
            np.setHSB(i, hue, 1.0, bri, 1, False)
        np.show()
        notif = _thread.getnotification()
        if (notif > 0) and (notif <= 100):
            bri =  notif / 100.0
        elif notif == 1000:
            _thread.sendmsg(_thread.getReplID(), "[%s] Run counter = %u" % (_thread.getSelfName(), pos))
        pos = pos + 1

import math
#---------------
def thrainbow():
    pos = 0
    np.brightness(25)
    while True:
        np.rainbow(pos, 3)
        notif = _thread.getnotification()
        if (notif > 0) and (notif <= 100):
            np.brightness(math.trunc(notif * 2.55))
            
        elif notif == 1000:
            _thread.sendmsg(_thread.getReplID(), "[%s] Run counter = %u" % (_thread.getSelfName(), pos))
        pos = pos + 1

# Start the Neopixels thread
npth=_thread.start_new_thread("Neopixel", thrainbow, ())


utime.sleep(1)

machine.heap_info()
_thread.list()

# Set neopixel brightnes (%)
#_thread.notify(npth, 20)
# Get counter value from Neopixel thread
#_thread.notify(npth, 1000)
```