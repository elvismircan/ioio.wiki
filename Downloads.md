# Downloads
In this page you'll find the official releases of all the software and firmware you'll need for working with IOIO, packed for easy download.

 - For information on how to install firmware images on your IOIO-OTG board, please refer to [The IOIODude Application page](IOIO-OTG-Bootloader-and-IOIODude).
 - For information on how to install firmware images on your IOIO V1 board, please refer to [The IOIO Manager Application page](The-IOIO-Manager-Application).

## Drivers

#### Windows
Extract [this file](https://raw.github.com/ytai/ioio/master/driver/ioio-win-driver.zip), then right-click the `.inf` file and click `Install`.
#### Linux
Copy [this udev rules file](https://github.com/ytai/ioio/raw/master/driver/50-ioio.rules) to the udev rules directory. More information [here](Using-IOIO-With-a-PC).
#### OSX
No driver needed.

## Tools

Latest versions of the tools:
<table>
<tr><th>Tool (link)</th><th>Version</th><th>Comments</th></tr>
<tr><td>[[IOIOManager|https://github.com/ytai/ioio/raw/master/release/apps/IOIOManager-6.apk]] (Android application)</td><td>1.5</td><td>[[Documentation|The-IOIO-Manager-Application]]</td></tr>
<tr><td>[[IOIODude|https://github.com/ytai/ioio/raw/master/release/apps/IOIODude-0103.zip]]</td><td>1.03</td><td>[[Documentation|IOIO-OTG-Bootloader-and-IOIODude]]</td></tr>
<tr><td>[[IOIOBridge|https://github.com/ytai/ioio/raw/master/release/apps/IOIOBridge-0103.zip]]</td><td>1.03</td><td>[[Documentation|IOIO-Bridge]]</td></tr>
</table>

Older versions of all the tools can be found [[here|https://github.com/ytai/ioio/tree/master/release/apps]].

## Client Software and IOIO Application Firmware Images
<table>

<tr><th>Version</th><th>Client-Side Software (IOIOLib and examples for Android and PC)</th><th>Application Image Bundle (click or scan)</th><th>Supported Platforms</th><th>Main Features</th></tr>

<!-- ******************* VERSION 5.06/5.07 ********************** -->
<tr>
  <td>5.06 / 5.07 (<b>release candidate</b>)</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0507.zip">App-IOIO0507.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0506.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0506.ioioapp"><br>App-IOIO0506.ioioapp</a>
  </td>
  <td>
    <ul>
      <li>IOIO0021</li>
      <li>IOIO0022</li>
      <li>IOIO0023</li>
      <li>IOIO0030</li>
    </ul>
    (Bootloader V3.x, Device Bootloader V4.x)
  </td>
  <td>
    Fixed some issues with OSX El Capitan / Ubuntu 14.x.
    See <a href="Release-Notes">release notes</a>.
  </td>
</tr>

<!-- ******************* VERSION 5.06/5.05 ********************** -->
<tr>
  <td>5.06 / 5.05 (<b>recommended</b>)</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0505.zip">App-IOIO0505.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0506.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0506.ioioapp"><br>App-IOIO0506.ioioapp</a>
  </td>
  <td>
    <ul>
      <li>IOIO0021</li>
      <li>IOIO0022</li>
      <li>IOIO0023</li>
      <li>IOIO0030</li>
    </ul>
    (Bootloader V3.x, Device Bootloader V4.x)
  </td>
  <td>
    [[A new way to build applications|Building-IOIO-Applications-With-Gradle]], based on Gradle, Maven and Android Studio. Improved reliability of OpenAccessory connections.
    See <a href="Release-Notes">release notes</a>.
  </td>
</tr>

<!-- ******************* VERSION 4.00 ********************** -->
<tr>
  <td>4.00</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0400.zip">App-IOIO0400.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0400.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0400.ioioapp"><br>App-IOIO0400.ioioapp</a>
  </td>
  <td>
    <ul>
      <li>IOIO0021</li>
      <li>IOIO0022</li>
      <li>IOIO0023</li>
      <li>IOIO0030</li>
    </ul>
    (Bootloader V3.x, Device Bootloader V4.x)
  </td>
  <td>
    Added [[capacitive sensing|Capacitive-Sensing]].
    See <a href="Release-Notes">release notes</a>.
  </td>
</tr>

<!-- ******************* VERSION 3.30 ********************** -->
<tr>
  <td>3.30</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0330.zip">App-IOIO0330.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0330.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0330.ioioapp"><br>App-IOIO0330.ioioapp</a>
  </td>
  <td>
    <ul>
      <li>IOIO0021</li>
      <li>IOIO0022</li>
      <li>IOIO0023</li>
      <li>IOIO0030</li>
    </ul>
    (Bootloader V3.x, Device Bootloader V4.x)
  </td>
  <td>
    Initial release which supports IOIO-OTG boards. Has little impact on V1 boards.
    See <a href="Release-Notes">release notes</a>.
  </td>
</tr>

<!-- ******************* VERSION 2.0 ********************** -->
<tr>
  <td>2.0</td>
  <td><a href="https://github.com/ytai/ioio/raw/master/release/software/App-IOIO0200.zip">App-IOIO0200.zip</a></td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/App-IOIO0200.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FApp-IOIO0200.ioioapp"><br>App-IOIO0200.ioioapp</a>
  </td>
  <td>
    <ul>
      <li>IOIO0001</li>
      <li>IOIO0002</li>
      <li>IOIO0003</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>Added ICSP to support IOIO Manager programmer.</li>
      <li>Changed behavior of the IOIO interface: do not disconnect automatically when encountering an incompatible firmware.</li>
      <li>Modified AbstractIOIOActivity to report disconnection and incompatible firmware.</li>
    </ul>
  </td>
</tr>
</table>
<a href="https://github.com/ytai/ioio/tree/master/release/software">Complete version archive (software)</a><br>
<a href="https://github.com/ytai/ioio/tree/master/release/firmware/application">Complete version archive (firmware)</a>

## IOIO Device Bootloader (for IOIO-OTG)

<table>
<tr><th>Version</th><th>Bootloader Image Bundle (click or scan)</th><th>Hex bundle (for use with a programmer)</th><th>Supported Hardware</th><th>Main Features</th></tr>
<!-- ******************* VERSION 4.02 + App 5.06 ********************** -->
<tr>
  <td>4.02 + App V5.06 (<b>release candidate for IOIO-OTG</b>)</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/device-bootloader/DevBoot-IOIO0402-App-IOIO0506.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fdevice-bootloader%2FDevBoot-IOIO0402-App-IOIO0506.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/device-bootloader/DevBoot-IOIO0402-App-IOIO0506.zip">DevBoot-IOIO0402-App-IOIO0506.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0020</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>A unified image containing Device Bootloader V4.02 and App V5.06. See <a href="Release-Notes">release notes</a> for each of them.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 4.02 ********************** -->
<tr>
  <td>4.02 (<b>release candidate for IOIO-OTG</b>)</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/device-bootloader/DevBoot-IOIO0402.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fdevice-bootloader%2FDevBoot-IOIO0402.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/device-bootloader/DevBoot-IOIO0402.zip">DevBoot-IOIO0402.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0020</li>
    </ul>
  </td>
  <td>
    See <a href="Release-Notes">release notes</a>.
  </td>
</tr>
<!-- ******************* VERSION 4.01 + App 5.00 ********************** -->
<tr>
  <td>4.01 + App V5.00 (<b>recommended for IOIO-OTG</b>)</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/device-bootloader/DevBoot-IOIO0401-App-IOIO0500.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fdevice-bootloader%2FDevBoot-IOIO0401-App-IOIO0500.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/device-bootloader/DevBoot-IOIO0401-App-IOIO0500.zip">DevBoot-IOIO0401-App-IOIO0500.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0020</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>A unified image containing Device Bootloader V4.01 and App V5.00. See <a href="Release-Notes">release notes</a> for each of them.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 4.01 ********************** -->
<tr>
  <td>4.01 (<b>recommended for IOIO-OTG</b>)</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/device-bootloader/DevBoot-IOIO0401.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fdevice-bootloader%2FDevBoot-IOIO0401.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/device-bootloader/DevBoot-IOIO0401.zip">DevBoot-IOIO0401.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0020</li>
    </ul>
  </td>
  <td>
    See <a href="Release-Notes">release notes</a>.
  </td>
</tr>
</table>
<a href="https://github.com/ytai/ioio/tree/master/release/firmware/device-bootloader">Complete version archive</a>

## IOIO Bootloader (for IOIO V1)
<table>

<tr><th>Version</th><th>Bootloader Image Bundle (click or scan)</th><th>Hex bundle (for use with a programmer)</th><th>Supported Hardware</th><th>Main Features</th></tr>

<!-- ******************* VERSION 3.11 + App 5.00 ********************** -->
<tr>
  <td>3.11 + App V5.00 (<b>recommended for IOIO V1</b>)</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0311-App-IOIO0500.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0311-App-IOIO0500.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0311-App-IOIO0500.zip">Boot-IOIO0311-App-IOIO0500.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
      <li>SPRK0020</li>
      <li>MINT0010</li>
    </ul>
  </td>
  <td>
    <ul>
      <li></li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.11 + App 4.00 ********************** -->
<tr>
  <td>3.11 + App V4.00 (<b>recommended for IOIO V1</b>)</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0311-App-IOIO0400.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0311-App-IOIO0400.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0311-App-IOIO0400.zip">Boot-IOIO0311-App-IOIO0400.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
      <li>SPRK0020</li>
      <li>MINT0010</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>A unified image containing Bootloader V3.11 and App V4.00. See <a href="Release-Notes">release notes</a> for each of them.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.06 + App 3.26 ********************** -->
<tr>
  <td>3.06 + App V3.26</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0306-App-IOIO0326.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0306-App-IOIO0326.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0306-App-IOIO0326.zip">Boot-IOIO0306-App-IOIO0326.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
      <li>MINT0010</li>
    </ul>
  </td>
  <td>
    <ul>
      <li>A unified image containing Bootloader V3.06 and App V3.26. See <a href="Release-Notes">release notes</a> for each of them.</li>
    </ul>
  </td>
</tr>

<!-- ******************* VERSION 3.06 ********************** -->
<tr>
  <td>3.06</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0306.ioioimg"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fbootloader%2FBoot-IOIO0306.ioioimg"></a>
  </td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/bootloader/Boot-IOIO0306.zip">Boot-IOIO0306.zip</a>
  </td>
  <td>
    <ul>
      <li>SPRK0012</li>
      <li>SPRK0013</li>
      <li>SPRK0014</li>
      <li>SPRK0015</li>
      <li>SPRK0016</li>
      <li>MINT0010</li>
    </ul>
  </td>
  <td>
    See <a href="Release-Notes">release notes</a>.
  </td>
</tr>
</table>
<a href="https://github.com/ytai/ioio/tree/master/release/firmware/bootloader">Complete version archive</a>

## Miscellaneous Application Firmware Images
<table>

<tr><th>Name / Version</th><th>Application Image Bundle (click or scan)</th><th>Supported Platforms</th><th>Main Features</th></tr>

<!-- ******************* BLINK V3 ********************** -->
<tr>
  <td>Blink V3</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/Blink-IOIO0003.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FBlink-IOIO0003.ioioapp"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0021</li>
      <li>IOIO0022</li>
      <li>IOIO0023</li>
      <li>IOIO0030</li>
    </ul>
    (Bootloader V3.x, Device Bootloader V4.x)
  </td>
  <td>
    <ul>
      <li>A very simple firmware application, which blinks the on-board LED (with no communication to the Android).</li>
    </ul>
  </td>
</tr>

<!-- ******************* BLINK V1 ********************** -->
<tr>
  <td>Blink V1</td>
  <td>
    <a href="https://github.com/ytai/ioio/raw/master/release/firmware/application/Blink-IOIO0001.ioioapp"><img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Fmaster%2Frelease%2Ffirmware%2Fapplication%2FBlink-IOIO0001.ioioapp"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0001</li>
      <li>IOIO0002</li>
      <li>IOIO0003</li>
    </ul>
    (Bootloader V1.x)
  </td>
  <td>
    <ul>
      <li>A very simple firmware application, which blinks the on-board LED (with no communication to the Android).</li>
    </ul>
  </td>
</tr>

<!-- ******************* RGB LED Matrix Firmware ********************** -->
<tr>
  <td>RGB LED Matrix</td>
  <td>   
 <a href="https://github.com/ytai/ioio/raw/rgb-led/release/firmware/application/App-MIRR0003.ioioapp?raw=true">
<img src="http://chart.apis.google.com/chart?cht=qr&chs=150x150&chl=https%3A%2F%2Fgithub.com%2Fytai%2Fioio%2Fraw%2Frgb-led%2Frelease%2Ffirmware%2Fapplication%2FApp-MIRR0003.ioioapp?raw=true"></a>
  </td>
  <td>
    <ul>
      <li>IOIO0021</li>
      <li>IOIO0022</li>
      <li>IOIO0023</li>
    </ul>
    (Bootloader V3.x)
  </td>
  <td>
    <ul>
  <li>Supports the 32x32 RGB LED Matrix from Seeedstudio</a> </li>
      <li>Supports the <a href="http://www.adafruit.com/products/420">16x32 RGB LED Matrix from Adafruit</a> </li>
 
    </ul>
  </td>
</tr>
</table>