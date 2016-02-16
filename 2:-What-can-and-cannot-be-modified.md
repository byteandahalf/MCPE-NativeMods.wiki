# Functions that cannot be hooked via Substrate  
MCPE has around 20,000 functions to date, but not all of these functions can be hooked to change the code. The following are instances where a function may be unable to be hooked via substrate.  


* **Functions that are less than 12 bytes in size** Since Substrate overwrites the first 12 bytes of a function to implement a detour, a function that is less than 12 bytes cannot be hooked by substrate and will instead begin to write over bytes of subsequent subroutines in the binary. This usually results in crash.  

* **Functions with weak symbols** If a function has a weak symbol it cannot be hooked using its name, and will instead need to be hooked by its actual address + aslr slide. (Also remember to | 1 on 32-bit systems for thumb mode)  
 
* **Functions with stripped symbols** While this is usually not the case for most functions in the Android version of MCPE, some functions in the final binary will not have a name (symbol) at its address. These functions may still be hooked using substrate by passing its actual address + aslr slide. (Also remember to | 1 on 32-bit systems for thumb mode)  

* **Functions that have been inlined** Mojang compiles MCPE with a high optimization level, which will cause many functions to be inlined. This means that many functions will be removed as a separate subroutine, and its instructions will instead be placed at each of the functions call locations. This optimization is impossible to reverse and difficult to workaround. Inlining is more prominent on MCPE iOS, since it is a complete executable rather than a shared library that the Android version is.  

# Virtual functions  
Functions that are found in vtables are very useful for hooking, since vtables are easy to access, virtual functions cannot be inlined, and hooking is very easy to accomplish(you simply need to replace the vtable pointer). You also do not need the actual address of the function or a symbol for the function.