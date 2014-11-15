Let's get setup to make our first mod.

## **Windows**
Find an MCPE apk, which I will not provide. Open it with 7-Zip, or just rename its extension to .rar. Look in the lib/armeabi-v7a/ folder, and extract the libminecraftpe.so file - that's our compiled library, all the compiled C++ code that MCPE uses.
If you're on iOS, then open the ipa (it must be decrypted first) and look for the file minecraftpe with no extension. This is our library for the iOS version.
Now, open IDA Evaluation Version (see "Prerequisites") and you will see this window:


![this window](http://i.imgur.com/eDmPBsc.png)


Untick "Display at startup". Now select Go.