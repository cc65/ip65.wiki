The TCP/IP library to be used by 6502 asm programmers using the [ca65](http://cc65.github.io/doc/ca65.html) macro assembler comes in **two** parts:

- The **core** library, which comes in two variants:
  - **ip65.lib** - Minimal IP stack with UDP only
  - **ip65_tcp.lib** - Full featured TCP/IP stack

- The **driver** library, which is specific for the target system and the Ethernet hardware:
  - C64
    - **c64rrnet.lib** - RR-Net (or clone) (default base addr: $de0x)
    - **c64eth64.lib** - ETH64 (default base addr: $de0x)
    - **c64wiz811.lib** - WIZ811MJ (default base addr: $de0x)
    - **c64combo.lib** - RR-Net or ETH64 or WIZ811MJ (default base addr: $de0x)

  - Apple ][
    - **a2uther.lib** - Uthernet (default slot: #3)
    - **a2lancegs.lib** - LANceGS (default slot: #3)
    - **a2uther2.lib** - Uthernet II (default slot: #3)
    - **a2combo.lib** - Uthernet or LANceGS or Uthernet II (default slot: #3)

  - ATARI 8-bit
    - **atrdragon.lib** - Dragon Cart (default base addr: $d500)

  - VIC20
    - **vic20rrnet.lib** - RR-Net (or clone) (default base addr: $980x)

There are no pre-built libraries for asm programs. The core libraries are built with `make` in the [ip65 directory](https://github.com/cc65/ip65/tree/master/ip65). The driver libraries are built with `make` in the [drivers directory](https://github.com/cc65/ip65/tree/master/drivers).

Make sure to first link the core library and then the driver library, otherwise there will be link errors.

The classic [IP65 main page](http://cc65.github.io/ip65/) contains general information including a link to the (outdated) [IP65 technical reference](http://cc65.github.io/ip65/doc/ref_frames.html). Additionally it may be of use to look at the programs in the [test directory](https://github.com/cc65/ip65/tree/master/test).