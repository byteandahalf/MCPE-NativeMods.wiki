Let's setup IDA so that we can start looking through the MCPE code.

## Setting up IDA
Let's grab evaluation version 6.9 of IDA from [the WayBack machine](https://web.archive.org/web/*/https://out7.hex-rays.com/files/*):
* Windows: https://web.archive.org/web/*/https://out7.hex-rays.com/files/idademo69_windows.exe
* Mac: https://web.archive.org/web/*/https://out7.hex-rays.com/files/idademo695_mac.tgz
* Linux: https://web.archive.org/web/*/https://out7.hex-rays.com/files/idademo695_linux.tgz

After you have downloaded this, grab MCPE's library from an apk:
* Extract the apk using Winrar or 7-zip. If all else fails just open the apk as a zip
* Navigate to lib/armeabi-v7a, and extract the file libminecraftpe.so from here.  


After you install and open IDA, you will see this window:
![this window](http://i.imgur.com/eDmPBsc.png)


Untick "Display at startup". Now select Go.
When you come to the main window, drag and drop libminecraftpe.so into the window. You will get this dialog:  

![popup](http://i.imgur.com/6i9QmAu.png)

Click the drop down menu that reads "MetaPC (disassemble all opcodes) [metapc]".
Select the option "ARM Little-endian [ARM]", then click the "Set" button. Click "OK".

You may get a popup requesting you to switch to proximity mode. I just select No since this mode is not easy to read.  

![proximity-view-warning](http://i.imgur.com/2IPZYT1.png)

Now wait a few minutes for IDA to parse the executable. The amount of time this takes depends on the speed of your computer. The output at the bottom will notify you on completion:  
![finished](http://i.imgur.com/515ogxS.png)


First thing's first, let's switch to graph mode since it's easier to read. Click anywhere inside the assembly window and press the space bar. You should switch to a view that looks like this:  
![graph-view](http://i.imgur.com/Rezui4V.png)


Let's also click the label on the functions window to sort the names of the functions in alphabetical order.  
![functions](http://i.imgur.com/Xvswbor.png)