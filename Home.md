<img alt="IOIO Logo" src="https://lh6.googleusercontent.com/-NtccMO1M7f4/UDhhwrx26UI/AAAAAAAAjTI/xwTI4Fb8xVQ/s887/ioio-logo.png">

# IOIO Documentation
Welcome!
Here you'll find all the documentation needed for using IOIO (pronounced "yo-yo") as well as contributing to its development.
If you find anything missing, you can help yourself and others by creating a ticket in the "Issues" menu above.

The IOIO is a board that provides a host machine the capability of interfacing with external hardware over a variety of commonly used protocols.
The original IOIO board has been specifically designed to work with Android devices. The newer IOIO-OTG ("on the go") boards work with both Android devices and PC's (details [here](http://ytai-mer.blogspot.com/2012/05/second-generation-of-ioio-is-in-works.html)).
The IOIO board can be connected to its host over USB or Bluetooth, and provides a high-level Java API on the host side for using its I/O functions as if they were an integral part of the client.

You can purchase a IOIO-OTG board online from:
- [Sparkfun Electronics](https://www.sparkfun.com/products/13613) (**primary manufacturer** - manufacturing, testing and service standards have been inspected).
- [SeeedStudio](http://www.seeedstudio.com/depot/IOIO-OTG-for-Android-p-1615.html) (**primary manufacturer** - manufacturing, testing and service standards have been inspected).
- [Duinopeak](http://duinopeak.com/store/index.php?route=product/product&product_id=87) (**OSHW manufacturer**).
- [Jaycon Systems](http://www.jayconsystems.com/ioio-otg.html).
- [LinkSprite](http://linksprite.com/wiki/index.php5?title=IOIO-OTG).
- [CuteDigi](http://www.cutedigi.com/development-tools/pic/ioio-otg-for-android.html).
- [AliExpress](http://www.aliexpress.com/item/IOIO-OTG-Android-Google-IO-PIC-microcontroller-Android-phones-controller-Free-Shipping-Dropshipin/1989404548.html).

Other versions can be purchased from [Jaycon Systems](http://www.jayconsystems.com/product_detail.php?prod_id=113), [IOIOMint version from Adafruit](https://www.adafruit.com/products/885) or the [Droidalyzer IOIO board](http://ledpixelart.com/droidalyzer.com/) from [SeeedStudio](http://www.seeedstudio.com/depot/droidalyzer-portable-android-development-kit-ioio-alcohol-detector-accessory-for-android-p-1221.html?cPath=138). Droidalyzer IOIO and IOIOMint have some additional features such as onboard LiPO, header pins and laser cut mint tin case.

You can get answers to questions and get news about IOIO on the [ioio-users discussion group](https://groups.google.com/d/forum/ioio-users).

The [IOIO Gallery](http://pinterest.com/ytaibt/ioio/) lists various IOIO projects to give you some ideas of what you can do with IOIO.

And this is [the blog of Ytai](http://ytai-mer.blogspot.com), the inventor of IOIO, where new developments are normally announced. Specifically, [this introductory post](http://ytai-mer.blogspot.com/2011/04/meet-ioio-io-for-android.html) provides a good overview of this technology.

## User Documentation

### Starters
- [[Read This Before Connecting|Read-This-Before-Connecting]] - a really short must-read for the impatient **to avoid damaging the board**.
- [[IOIO Beginner's Guide|IOIO-Beginner's-Guide]] - a "getting started" step-by-step tutorial for building your first IOIO application.
- [[Eclipse Troubleshooting|Eclipse Troubleshooting]] - problems and solutions to common Eclipse-related problems.

### Hardware
- [[Getting to Know the IOIO-OTG Board|Getting-To-Know-The-IOIO-OTG-Board]] - information about the IOIO-OTG board and the I/O pins.
- [[Getting To Know The IOIO V1 Board|Getting-To-Know-The Board]] - information about the IOIO board and the I/O pins.
- [[Power Supply (IOIO-OTG)|Power-Supply-OTG]] - how to power the IOIO-OTG board, power considerations.
- [[Power Supply (IOIO V1)|Power-Supply]] - how to power the IOIO V1 board, power considerations.

### Connectivity

**Android:**
- [[IOIO Over ADB|IOIO-Over-ADB]]
- [[IOIO Over Bluetooth for Android|IOIO-Over-Bluetooth]]
- [[IOIO Over OpenAccessory|IOIO-Over-OpenAccessory]]

**PC:**
- [[Using IOIO With a PC|Using-IOIO-With-a-PC]]
- [[IOIO Over Bluetooth for PC|IOIO-Over-Bluetooth-for-PC]]

### Software
- [[IOIOLib Basics|IOIOLib-Basics]] - overview of IOIOLib.
- [[IOIOLib Core API|IOIOLib-Core-API]] - introduction to the `IOIO` interface.
- [[IOIOLib Application Framework|IOIOLib-Application-Framework]] - an important set of utilities that simplify IOIO-based application authoring.
- [[Building IOIO Applications With Gradle|Building-IOIO-Applications-With-Gradle]] - the latest and greatest way for building IOIO applications using Gradle, Maven and Android Studio.
- [[Digital I/O|Digital-IO]] - get those 0's and 1's in and out.
- [[Analog Input|Analog-Input]] - measure voltage.
- [[PWM Output|PWM-Output]] - generate pulse width modulation signals.
- [[Pulse Input|Pulse-Input]] - measure pulse width and frequency.
- [[UART|UART]] - communicate with serial devices.
- [[SPI|SPI]] - control SPI devices as a host.
- [[TWI|TWI]] - control I²C and SMBus devices as a host.
- [[Capacitive Sensing|Capacitive-Sensing]] - touch-sensing by measuring capacitance.
- [[Motor Control Sequencer|Motor-Control]] - precise and synchronized control of various kinds of motors and actuators.

### Resources
- [[Downloads|Downloads]] - this page has links to download all the software and firmware you'll need for development.
- [[Release Notes|Release-Notes]] - change log of the various versions of the software and firmware.
- [[Supported Devices|Supported-Devices]] - a list of all tested devices. 
- [[Supported Bluetooth Dongles|Supported-Bluetooth-Dongles]] - a list of all tested bluetooth dongles. 

### Tools
- [[IOIO-OTG Bootloader and IOIODude|IOIO-OTG-Bootloader-and-IOIODude]] - a guide on using the IOIODude application that lets you upgrade the firmware on your IOIO-OTG board.
- [[The IOIO Manager Application|The-IOIO-Manager-Application]] - a guide on using the Android application that lets you upgrade the firmware on your IOIO v1 board.
- [[IOIO Bridge|IOIO-Bridge]] - use IOIO with the Android emulator or with a target Android being debugged.

## Developer Documentation
*Most users shouldn't care about this section. This is only relevant if you want to take part in developing IOIO or interested in hacking the underlying IOIO software.*

If you're interested in taking part in IOIO development, please apply for membership in the [ioio-dev discussion group](https://groups.google.com/forum/?pli=1#!forum/ioio-dev).

- [[IOIO Developer Getting Started Guide|IOIO-Developer-Getting-Started-Guide]]