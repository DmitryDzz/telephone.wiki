I use this [Arduino GSM/GPRS shield](http://www.tinyosshop.com/index.php?route=product/product&product_id=464).

And there's one strange feature: after turning the shield on, GSM modem is not powered. To turn the modem on you should press and hold "sim900-power" button on the shield for 1 second.

Luckily, there's a way to turn on the modem automatically. You should set D8 to HIGH in setup() function. Sometimes it doesn't work. I believe the reason is that 750 mA of my power adapter is not enough.

Arduino pins:

* D2, D3: software serial RX/TX pins to communicate with the shield.
* D7: there's a jumper "RI-D7" on the shield. Actualy jumper is absent - just two pads for soldering. "RI" means "ring indicator". So incomming call can be handled receiving LOW on D7 pin.
* D8: set this pin to HIGH level to activate GSM modem automatically.