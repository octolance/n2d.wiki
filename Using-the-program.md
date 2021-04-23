<h2> How to download, run and use N2D to flash your device. </h2>
<div id="dr">
<h3> Download and Run </h3>
<p> Find the latest release from <a href="https://github.com/realmrvodka/n2d/releases"> here </a> and download it to your computer. You do not need administration privileges in order to run it. </p>
<ol>
   <li> Download the program from the link above. </li>
   <li> Right click <b>n2dapp.exe</b> and select <b>Properties</b>.
   <li> Tick <b>Unblock</b> and select <b>OK</b> 
   <br> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/fp.png"/> </li>
   
   <li> Double click on <b>n2dapp.exe</b>.
</ol>
</div>

<div id="usr">
<h3> Using the program </h3>
   <ol>
      <li> When starting the program, you will be greeted by the homepage. From here you must select your image file, you can do this by selecting from your file system or use the N2D browser to select from the deauther repo. <br> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/n2d-hpg.png" width="50%" height="50%"/> </li>
      <li> In this example, we are going to pick an image from the deauther repository. When selecting the picker option the following page loads. If your target device does not have a file name, i.e. "*" - then you must select the revision on the right. <br> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/n2d-imgsel.png" width="50%" height="50%"/> <br> Otherwise, you can press select right away. <br> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/n2d-imgsel1.png" width="50%" height="50%"/></li>
      <li> After selecting the image, you will be prompted for permission to access the internet. You must allow if you want to continue. After allowing a screen like this may appear. <br> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/n2d-imgdn.png" width="50%" height="50%"/> </li>
      <li> Now you are ready to select your device. (The download may continue in the background) Press the select button and choose from a list of available devices. (You might need to wait a second before they load).
     <br> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/n2d-dvsel.png" width="50%" height="50%"/> <br> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/n2d-dvsel1.png" width="50%" height="50%"/> </li>
      <li> Once you've selected the device, you will be returned to the main page. <br> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/n2d-usbok.png" width="50%" height="50%"/> <br> The green USB indicator will show that your device is still connected. </li>
      <li> If the device disconnects, the indicator will turn red and the next step will be disabled until you select a new device or the device reconnects. <br> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/n2d-usbbad.png" width="50%" height="50%"/>  </li>
      <li> Upon pressing flash, you will be directed to the flash page which will show an animated lightning bolt indicating progress. <br> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/n2d-fshs.png" width="50%" height="50%"/> </li>
     <li> You can choose to view diagnostic information which will display esptool's output. <br> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/n2d-fsh.png" width="50%" height="50%"/>  </li>
     <li> Upon flash completion the program will conclude that it is finished. <br> <img src="https://raw.githubusercontent.com/realmrvodka/n2d/master/github/n2d-done.png" width="50%" height="50%"/> <br> If you suspect flashing has failed, or the program has displayed a fail message, please check the program log in the same directory as the executable for messages from esptool. If you encounter problems that you cannot resolve, feel free to ask by raising an issue. </li>
   </ol>

<h4> If all went well, congrats. You've done it. Go pwn some AP's. (Only if you have permission of course!) </h4>

<h3> Deauther AP </h3>
<p> <b> AP Name: </b> pwned <br>
<b> AP Key: </b> deauther </p>

<h5> © realmrvodka 2021 </h5>
</div>