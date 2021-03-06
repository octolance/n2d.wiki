<h2> Customize how flashing is done. </h2>
<p> While N2D is designed to be beginner-friendly, it would also be ideal if more advanced users could customize the flashing properties. </p>

<div id="fs">
<h3> Flash Speed </h3>
<p> Now it is important to know that N2D rewrites the definition for this in the settings page. "Flash Speed" refers to N2D's own configurations of baudrate and Espressif flash modes. Below the screenshot you will find a table of flash speed definitions.</p>
<img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/adv-fs.png"/>
<br><br>
<table>
   <tr>
      <th>
         Speed Selection
      </th>
      <th>
         Baud Rate
      </th>
      <th>
         Flash Mode
      </th>
   </tr>
   <tr>
      <th>
         Slow
      </th>
      <th>
         9600
      </th>
      <th>
         dout
      </th>
   </tr>
   <tr>
      <th>
         Default
      </th>
      <th>
         115200
      </th>
      <th>
         dout
      </th>
   </tr>
   <tr>
      <th>
         Normal
      </th>
      <th>
         115200
      </th>
      <th>
         dio
      </th>
   </tr>
   <tr>
      <th>
         Fast
      </th>
      <th>
         115200
      </th>
      <th>
         qio
      </th>
   </tr>
   <tr>
      <th>
         Lightning
      </th>
      <th>
         921600
      </th>
      <th>
         qio
      </th>
   </tr>
</table>
</div>

<div id="bd">
<h3> Baud Rate </h3>
<p> The baud rate (sometimes referred to as bitrate) is the number of pulses (or bits*) per second sent to the device. The recommended baud rate is 115200 as it balances speed and stability of the flashed software. </p>
<img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/adv-bd.png"/>
</div>

<div id="fm">
<h3> SPI Flash Mode </h3>
<p> The SPI flash mode refers to the flashing method used by esptool.py <a href="https://github.com/espressif/esptool/wiki/SPI-Flash-Modes">(see more info)</a>. The recommended mode to use by SpaceHuhn is dout. Dio is faster and I would recommend using it if your device supports it (which most do).</p>
<h5> ⚠ Using qio mode means GPIO pins 9 & 10 (SD2 & 3) cannot be used and the software may crash. <a href="https://github.com/spacehuhntech/esp8266_deauther/wiki/Installation#flash-mode"> More info here </a></h5>
<img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/adv-fm.png"/>
</div>

<div id="ao">
<h3> Argument Override </h3>
<p> N2D also allows users to use their own esptool commands for a specific configuration that N2D cannot provide by default. However, this function will override all automatic arguments given to esptool. </p>
<h5> ⚠ Even if you use this feature, you are still required to select an image file and your device before running the command. </h5>
<img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/adv-arg.png"/>
</div>