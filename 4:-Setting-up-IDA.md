Let's get setup to make our first mod.

## Setting up IDA
Let's grab the latest evaluation version of IDA from [the hexrays website](https://www.hex-rays.com/products/ida/support/download_demo.shtml) (click the image for your operating system).
After you have downloaded this, grab MCPE's library from an apk:
* Extract the apk using Winrar or 7-zip. If all else fails just open the apk as a zip
* Navigate to lib/armeabi-v7a, and extract the file libminecraftpe.so from here.


![this window](http://i.imgur.com/eDmPBsc.png)


Untick "Display at startup". Now select Go.
When you come to the main window, drag and drop the library from above into the window. You will see this pop up:

![popup](http://i.imgur.com/6i9QmAu.png)

Click the drop down menu that reads "MetaPC (disassemble all opcodes) [metapc]".

Select the option "ARM Little-endian [ARM]", then click the "Set" button. Click "OK".
If you opened an Android lib, you'll see this:

![droid_error](http://i.imgur.com/oWaUgh8.png)

Don't worry about this, just click "OK".


If you opened an iOS lib, you'll see this:

![ios_error](http://i.imgur.com/GSFm8Pz.png)

Just click "Yes" and it will continue.

**IF YOU SEE THIS WINDOW COME UP, CLICK NO:**

![proximity-view-warning](http://i.imgur.com/2IPZYT1.png)

Now wait a few minutes, depending on the speed of your computer. The output window at the bottom will say this when it completes:

![cool](http://imgur.com/8yIt0aU)


Now if you're not in graph view, make sure you are. Right click anywhere in the code window (the large, main window I guess), and select Graph View. If this isn't there, you're probably already in graph view. It should look something like this:

![graph-view](http://i.imgur.com/eGZuc2H.png)


Last step is to find the functions window on the left and click the upper part of the box:

![functions](http://i.imgur.com/Xvswbor.png)

This will sort all of the function names in alphabetical order.

## **Now you're done!**
Now you have IDA all set up, You're ready to move on to the next step! :)