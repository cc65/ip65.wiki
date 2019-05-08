Date65 is a Network Time Protocol (NTP) client. 

It is currently available for the C64, the enhanced Apple //e and the Atari.

Date65 doesn't support a static IP configuration so a DHCP server is obligatory.

It shows the current time for the _CET (UTC +1)_ time zone. If you want to use Date65 regularily you may want to adjust it to your local time zone. To do so you need to modify the Date65 [source code](https://github.com/cc65/ip65/blob/master/apps/date65.c#L1-L10) and rebuild the program - see the [Makefile](https://github.com/cc65/ip65/blob/master/apps/Makefile) for details. The same goes for connecting to an NTP server different from _pool.ntp.org_ or reducing the verbosity.

### C64

The C64 version of Date65 supports the [RR-Net](http://wiki.icomp.de/wiki/RR-Net) and the [ETH64](https://www.ide64.org/eth64.html) Ethernet devices.

Date65 sets the CIA1 Time Of Day (TOD) clock to the time displayed.

### Enhanced Apple //e

The Apple //e version of Date65 supports the [Uthernet](https://web.archive.org/web/20150323031638/http://a2retrosystems.com/products.htm), the [LANceGS](https://web.archive.org/web/20010331001718/http://lancegs.a2central.com:80/) and the [Uthernet II](http://www.a2retrosystems.com/products.htm) Ethernet cards.

The file **DATE65** is the actual program. It is intended to be run from BASIC.SYSTEM and returns directly to BASIC. The file **DATE65.SYSTEM** is intended to be run from a ProDOS selector without the need for BASIC.SYSTEM and returns to the selector (after an additional key press).

Date65 presumes the Ethernet card to reside in slot 3. If however your Ethernet card resides in a different slot you can create a file named **ETHERNET.SLOT**. Only the first byte of that file is relevant. This byte can either represent your Ethernet card slot as binary value (e.g. $04 for slot 4), as ASCII digit (e.g. $34 for slot 4) or as Apple TEXT digit (e.g. $B4 for slot 4).

If Date65 finds the current ProDOS time to be 0:00 it assumes no real time clock (RTC) to be active. In that case it sets the current ProDOS date to the date displayed. It deliberately does **not** change the current ProDOS time from 0:00 as that would be inaccurate a minute later anyhow.

### ATARI

The ATARI version of Date65 supports the [Dragon Cart](https://www.atari8ethernet.com) and the [Dracarys](https://atariage.com/forums/topic/287376-preannouncement-dragon-cart-ii/) Ethernet devices.

The CC65 runtime functions for setting and getting the time only support [SpartaDOS X](http://spartadosx.com). So
on [SpartaDOS X](http://spartadosx.com) 4.40 and higher Date65 can set the system time/date. This is especially useful if no realtime clock hardware is present. In this case typically **JIFFY.SYS** is used to handle date and time. **DATE65.COM** (the executable file) can be run on system startup on those system so that the current date and time doesn't have to be entered by the user.