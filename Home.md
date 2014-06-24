Welcome to the contiki wiki!

Getting Help
============

Website
-------
Check the [Contiki website](http://www.contiki-os.org/)

Stackoverflow
-------------
Please submit your questions with the [Contiki tag on Stackoverflow](http://stackoverflow.com/questions/tagged/contiki)

Bug reports:
------------
Use the [Issue Tracker](https://github.com/contiki-os/contiki/issues?state=open) provided by Github.

Mailing List
------------
For Contiki development discussion you can use the [mailing list](https://lists.sourceforge.net/lists/listinfo/contiki-developers)

IRC
---
Join #contiki-os channel at irc.freenode.net for live community discussion: http://freenode.net/irc_servers.shtml


Code Contributions
==================

Have code that you'd like to contribute to Contiki? Great! See [[Code Contributions]] for instructions how to get it included in the Contiki tree!

Platforms Guides
=================

## Set up an AVR Build Chain

If you have downloaded Instant Contiki from the [**download page**](http://www.contiki-os.org/download.html), the build environnement it ships with already provides the tools required to program and flash the NooliBerry. However if you obtained the Contiki sources directly, you need to install an AVR toolchain if you haven't already done so.

### On Linux: AVR-GCC Build Environment:

Install **GCC for AVR** for building and **avrdude** for programming, which are both available in the standard debian packages.

<pre>  apt-get install gcc-avr avr-libc avrdude</pre>

To verify your AVR build environnement installation, try to compile Contiki applications for AVR platforms:

<pre>  cd contiki/examples/hello-world
  make TARGET=nooliberry
</pre>

This generates **hello-world.nooliberry**, an ELF-formatted version of the Contiki *Hello World!* application, built for the Nooliberry.

### On Windows: AVR Studio Build Environment

Install **both** AVR Studio, an IDE for developing applications for AVR devices, and WinAVR which provides compiling and programming support.
* download and install [**AVR Studio**](http://www.atmel.com/microsite/atmel_studio6/)
* download and install [**WinAVR**](http://winavr.sourceforge.net/)

## Build Contiki's slip-radio application for the Nooliberry

<pre>  cd $CONTIKI_HOME/examples/ipv6/slip-radio
  make TARGET=nooliberry
</pre>

It should produce **slip-radio.nooliberry** which is the ELF file that you will use to program the Nooliberry.

## Program the Slip-Radio firmware on the Nooliberry

To load the program into the device, you have to plug a jtag programmer on the JTAG1 pin header located below the module. The device has to be powered on, else, the jtag will not be able to program it.

![JTAG connection](images/nooliberry-jtag.png)

### Program using AVR Dude (not compatible with JTAGICE III)

Run the following command:

<pre>  avrdude -c jtagmkII -P usb -p m1281 -U flash:w:slip-radio.nooliberry</pre>

The command specifies that we use jtagice mkII programmer. If you are not sure what to use here, you can find you programmer option by running the command: 

<pre>  avrdude -c asdf</pre>

### Program using AVR Studio

Open the programming panel

![JTAG connection](images/avr-flash.png)

Select your tool and select the atmega1281 device (the read button allow you to be sure that the communication between your tool and the atmel module works)

![JTAG connection](images/avr-jtag.png)

On the memories panel you can program the device.

![JTAG connection](images/avr-program.png)
