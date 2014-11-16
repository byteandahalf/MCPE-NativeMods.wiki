Let's get setup to make our first mod.

## **Windows**
Find an MCPE apk, which I will not provide. Open it with 7-Zip, or just rename its extension to .zip and extract. Look in the lib/armeabi-v7a/ folder, and extract the libminecraftpe.so file - that's our compiled library, all the compiled C++ code that MCPE uses.
If you're on iOS, then open the ipa (it must be decrypted first) and look for the file minecraftpe with no extension. This is our library for the iOS version.
Now, open IDA Evaluation Version (see "Prerequisites") and you will see this window:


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