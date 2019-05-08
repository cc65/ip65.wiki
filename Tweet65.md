Tweet65 triggers an [If This Then That](https://ifttt.com/) maker webhook which is supposed to be configured to post a tweet on [Twitter](https://twitter.com/).

It is currently available for the C64, the enhanced Apple //e and the Atari.

Tweet65 doesn't support a static IP configuration so a DHCP server is obligatory.

It is primarily an example for triggering an IFTTT maker webhook - which is really simple: Just call
[ip65_init](https://github.com/cc65/ip65/blob/master/inc/ip65.h#L44), then [dhcp_init](https://github.com/cc65/ip65/blob/master/inc/ip65.h#L105) and finally [ifttt_trigger](https://github.com/cc65/ip65/blob/master/apps/ifttt.h#L15).

Note: For receiving an IFTTT maker webhook you may read [[IFTTT]]. 

If you however want to use Tweet65 as is to post a tweet on [Twitter](https://twitter.com/) then you need to set up an _Applet_ on IFTTT like this:

* Create an [If This Then That](https://ifttt.com/) account and sign in.
* Choose **New Applet**.
* Click **+this**.
* Search for `webhooks`.
* Click **Connect**.
* Click **Receive a web request**.
* Set **Event Name** to `tweet`.
* Click **Create trigger**.
* Click **+that**.
* Search for `twitter`.
* Click **Connect**
* Enter your [Twitter](https://twitter.com/) account data in popup window.
* Click **Post a tweet**.
* Set **Tweet text** to `{{Value1}}`.
* Click **Create Action**.
* Click **Finish**.

Now your _Applet_ is complete. But in order to actually trigger it you need to know the key that IFTTT generated for your maker webhook:

* Click your account name in the upper right.
* Click **Services**.
* Search for `webhooks`.
* Click **Documentation** in the upper right.
* Note the chars after **Your key is:**

When you run Tweet65 for the first time it asks you for your _IFTTT webhook key_. If you enter any chars they will be saved in the file **IFTTT.KEY** for subsequent runs. After successful network initialization Tweet65 asks for the _Text_ of your tweet. If you enter any chars it triggers your webhook in order to have the tweet posted.

### C64

The C64 version of Tweet65 supports the [RR-Net](http://wiki.icomp.de/wiki/RR-Net) and the [ETH64](https://www.ide64.org/eth64.html) Ethernet devices.

### Enhanced Apple //e

The Apple //e version of Tweet65 supports the [Uthernet](https://web.archive.org/web/20150323031638/http://a2retrosystems.com/products.htm), the [LANceGS](https://web.archive.org/web/20010331001718/http://lancegs.a2central.com:80/) and the [Uthernet II](http://www.a2retrosystems.com/products.htm) Ethernet cards.

The file **TWEET65** is the actual program. It is intended to be run from BASIC.SYSTEM and returns directly to BASIC. The file **TWEET65.SYSTEM** is intended to be run from a ProDOS selector without the need for BASIC.SYSTEM and returns to the selector (after an additional key press).

Tweet65 presumes the Ethernet card to reside in slot 3. If however your Ethernet card resides in a different slot you can create a file named **ETHERNET.SLOT**. Only the first byte of that file is relevant. This byte can either represent your Ethernet card slot as binary value (e.g. $04 for slot 4), as ASCII digit (e.g. $34 for slot 4) or as Apple TEXT digit (e.g. $B4 for slot 4).

### ATARI

The ATARI version of Tweet65 supports the [Dragon Cart](https://www.atari8ethernet.com) and the [Dracarys](https://atariage.com/forums/topic/287376-preannouncement-dragon-cart-ii/) Ethernet devices.