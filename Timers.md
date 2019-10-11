
# Timer callbacks

The next thing we can do is register a callback function for the timer to
execute when it triggers (see the `switch tutorial <5_switch.rst>`_ for an
introduction to callback functions)::

    >>> tim.callback(lambda t:pyb.LED(1).toggle())

This should start the red LED flashing right away.  It will be flashing
at 5 Hz (2 toggle's are needed for 1 flash, so toggling at 10 Hz makes
it flash at 5 Hz).  You can change the frequency by re-initialising the
timer::

    >>> tim.init(freq=20)

You can disable the callback by passing it the value ``None``::

    >>> tim.callback(None)

The function that you pass to callback must take 1 argument, which is
the timer object that triggered.  This allows you to control the timer
from within the callback function.

We can create 2 timers and run them independently

```python

    >>> tim4 = pyb.Timer(4, freq=10)
    >>> tim7 = pyb.Timer(7, freq=20)
    >>> tim4.callback(lambda t: pyb.LED(1).toggle())
    >>> tim7.callback(lambda t: pyb.LED(2).toggle())
```
Because the callbacks are proper hardware interrupts, we can continue
to use the pyboard for other things while these timers are running.

# Making a microsecond counter

You can use a timer to create a microsecond counter, which might be
useful when you are doing something which requires accurate timing.
We will use timer 2 for this, since timer 2 has a 32-bit counter (so
does timer 5, but if you use timer 5 then you can't use the Servo
driver at the same time).

We set up timer 2 as follows::

    >>> micros = pyb.Timer(2, prescaler=83, period=0x3fffffff)

The prescaler is set at 83, which makes this timer count at 1 MHz.
This is because the CPU clock, running at 168 MHz, is divided by
2 and then by prescaler+1, giving a frequency of 168 MHz/2/(83+1)=1 MHz
for timer 2.  The period is set to a large number so that the timer
can count up to a large number before wrapping back around to zero.
In this case it will take about 17 minutes before it cycles back to
zero.

To use this timer, it's best to first reset it to 0::

    >>> micros.counter(0)

and then perform your timing::

    >>> start_micros = micros.counter()

    ... do some stuff ...

    >>> end_micros = micros.counter()