The TCP/IP library to be used by C programmers using the [cc65](https://cc65.github.io/doc/cc65.html) 6502 C cross compiler comes in **two** parts:

- The **core** library, which comes in two variants:
  - **ip65.lib** - Minimal IP stack with UDP only
  - **ip65_tcp.lib** - Full featured TCP/IP stack

- The **driver** library, which is specific for the cc65 target system:
  - **ip65_c64.lib** - [c64](https://cc65.github.io/doc/c64.html)
  - **ip65_apple2.lib** - [apple2](https://cc65.github.io/doc/apple2.html) and [apple2enh](https://cc65.github.io/doc/apple2enh.html) (default Ethernet card slot: #3)
  - **ip65_atari.lib** - [atari](https://cc65.github.io/doc/atari.html#ss3.1)
  - **ip65_atarixl.lib** - [atarixl](https://cc65.github.io/doc/atari.html#ss3.2)

All libraries for C programs are contained in the respective [target system .zip files](https://github.com/cc65/ip65/releases).

Make sure to first link the core library and then the driver library, otherwise there will be link errors.

The TCP/IP APIs to be used by C programs are detailed in the [IP65 header file](https://github.com/cc65/ip65/blob/master/inc/ip65.h) which is contained in the .zip files too.

To understand how to use the TCP/IP APIs look at the bare-bones [UDP program](https://github.com/cc65/ip65/blob/master/test/udp.c) and bare-bones [TCP program](https://github.com/cc65/ip65/blob/master/test/tcp.c). To see them in action use the [peer program](https://github.com/cc65/ip65/blob/master/test/peer.c).

For a simple yet complete TCP/IP program look at the [Date65](https://github.com/cc65/ip65/blob/master/apps/date65.c) source code.

For a more complex TCP/IP program look at the [HttpFileServer65](https://github.com/cc65/ip65/blob/master/apps/hfs65.c) source code.