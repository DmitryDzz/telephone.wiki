I use this [Arduino GSM/GPRS shield](http://www.tinyosshop.com/index.php?route=product/product&product_id=464).

And there's one strange feature: after turning the shield on, GSM modem is not powered. To turn the modem on you should press and hold "sim900-power" button on the shield for 1 second.

Luckily, there's a way to turn on the modem automatically. You should set D8 to HIGH in setup() function. Sometimes it doesn't work. I believe the reason is that 750 mA of my power adapter is not enough.