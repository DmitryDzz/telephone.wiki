The telephone's power source is Li-Po 7.4V accumulator. That is not enough to power the phone's bell. It ... at least 60

Arduino Uno is used as a square wave generator. The Arduino sketch sample is named [bell_test](https://github.com/DmitryDzz/telephone/tree/master/bell_test). Fritzing sample is named [bell-booster.fzz](https://github.com/DmitryDzz/telephone/blob/master/documents/booster/bell-booster.fzz).

Here is the schematic:
![Bell controller schematic](https://cloud.githubusercontent.com/assets/1957839/13547346/44197014-e2e0-11e5-8686-6a330f618632.png)

**Pin 8** — high frequency signal for voltage booster. The signal depends on L1 inductor. The goal is to boost 7.4 DC volts up to 60–80 AC volts on L2 load (bell coil). My L1 inductor has R29.5×19×14.9 ferrite toroid core (B64290-L647-X87, N87) with 450 turns on 0.5 mm enameled copper wire. The maximum voltage on the load was at 4.2 kHz and 89.6% duty cycle.

**Pin 9** and **pin 10** — 25 Hz, 50% duty cycle signal for sound modulation.

Logic zero on pins 8, 9 and 10 stops high voltage generation and sound modulation. Logic 1 on both pins 9 and 10 simultaneously is **not allowed**. The signals on pin 9 and 10 are synchronized and illustrated below:

![bell-sound-pins-signals](https://cloud.githubusercontent.com/assets/1957839/13548788/6c73089e-e309-11e5-94bd-663b5b1424d5.png)

Based on these signals on pins 9 and 10 the final signal on the bell coil (L2) looks something like a sine wave:

![bell-coil-signal](https://cloud.githubusercontent.com/assets/1957839/13548791/755ff5b6-e309-11e5-8a5a-c9a3eb53e5d6.png)
