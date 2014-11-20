So now we know the basics, but let's put these together to make our first basic mod!  
  
## **ANDROID:**
In this mod, we'll make all client messages read "TEH GAME WAS HAXED!!". Client messages are messages that appear on your screen like "You can only sleep at night", or like this seen in ModPE mods:  
![clientmessage](http://i.imgur.com/90f77Rh.png)  
To do this, we're going to need to find the function that sends client messages and hook it. You can search through the functions window for a while to find this, or I can just tell you that it's Gui::displayClientMessage(string).  
  
Now download the mod template file [here](https://dl-web.dropbox.com/get/Native%20Mod%20Template.zip?_subject_uid=322228480&w=AAA3TO6LV1nKQKcbyhIZLzYn73ae6qjS6Ko2SaobUEtMEA&dl=1), navigate to the jni folder. Copy your libminecraftpe.so file (that you're using in IDA) into this folder. Now open the file called mod.cpp.  
In your mod.cpp file, add the first few important lines:  
`#include <jni.h>`  
`#include <mcpelauncher.h>`  
`#include <dlfcn.h>`  
`#include <android/log.h>`  
  
**jni.h** allows us to use JNI related stuff, such as the JNI_OnLoad macro.  
**mcpelauncher.h** allows us to use functions provided by BlockLauncher (mainly substrate functions like MSHookFunction)  
**dlfcn.h** allows us to use dlopen and dlsym. These are used in Android mods rather than MobileSubstrate functions, because of some limitations MS has on Android  
**android/log.h** allows us to print to CatLog, a sort of console that's useful for all sorts of Android developers, but requires root access to use.  
  
Now down at the bottom of your mod.cpp file, add the following lines:  
`JNIEXPORT jint JNI_OnLoad(JavaVM* vm, void* reserved) {`  
`     void* handle = dlopen("libminecraftpe.so", RTLD_LAZY);`  
`     dlerror();`  
`     // insert hooks here`  
`     const char* error = dlerror();`  
`     if(error) __android_log_print(ANDROID_LOG_INFO, TAG, "dlerror: %s", error);`  
`     return JNI_VERSION_1_2;`  
`}`  
  
Your mod.cpp file should now look like this:  
![temp](http://i.imgur.com/vnjsJxW.png)  
