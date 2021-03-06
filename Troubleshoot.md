<h2> Common problems & how to fix them. </h2>

<div id="dt">
<h3> My device isn't being detected! </h3>
<p> If you can't seem to get the program to recognise your ESP8266, follow these steps to try and rectify the problem. </p>
<ul>
   <li> Make sure you have the correct drivers installed for your device, see the section below for guidance. </li>
   <li> Try a different, and preferably a shorter, USB cable. Some USB cables do not have, or have poor, data lines which can cause this issue. </li>
   <li> Ensure that the device appears in device manager under Windows, if you're not using Windows then the program might not work properly, e.g. under 
   Wine.
</ul>
</div>

<div id="dg">
<h3> Driver Guide </h3>
<p> Installing drivers can be tedious, especially if you don't know which one you need. This guide will show you how to identify your UART chip and point you to the correct place to install drivers. </p>
<ul>
   <li> Most ESP8266 devices either use the <b>CP210x</b> or <b>CH340</b> UART chips. </li>
   <li> Some Arduino based devices use the <b>FTDI</b> chip. </li>
</ul>
<h4> Identifying UART chips. </h4>
<p> The easiest way of doing this is visually. Take a look and decide which one is closest to your device. </p>
<table>
   <tr>
      <th> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/cp210x.png"/> </th>
      <th> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/ch340g.png"/> </th>
      <th> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/ftdi.png"/> </th>
   </tr>
   <tr>
      <th> NodeMCU with a CP2102 (CP210x) UART chip. </th>
      <th> NodeMCU with a CH340G (CH340) UART chip. </th>
      <th> Arduino NANO with an FTDI UART chip. </th>
   </tr>
</table>

<p> Once identified, download the appropriate driver here. If you are unsure, just install them all. Only one of them will be able to communicate with your device.</p>
<ol>
   <li> CP210x <a href="https://www.silabs.com/documents/public/software/CP210x_Universal_Windows_Driver.zip">Download</a> </li>
   <li> CH340 <a href="https://sparks.gogo.co.nz/assets/_site_/downloads/CH34x_Install_Windows_v3_4.zip">Download</a></li>
   <li> FTDI <a href="https://www.ftdichip.com/Drivers/CDM/CDM%20v2.12.28%20WHQL%20Certified.zip">Download</a></li>
</ol>
</div>

<div id="ask">
<h3> Asking for help </h3>
<p> Still can't figure it out? Not a problem, simply ask for help by raising an issue and we'll be happy to help. It would be very beneficial if you could provide as much information as you can relating to your problem, e.g. windows device manager info, event viewer logs relating to the problem, output from the program, etc. You can never give too much information :p</p>
</div>