Let's look at the subroutine for the Item::Item constructor from the last tutorial. Double click on this function in the functions window. This will bring up either this  
![text](http://i.imgur.com/gN0Ce9s.png)  
or this  
![graph](http://i.imgur.com/vZefdAi.png)  
If you see the former (text view), you'll need to switch to graph view. Right click anywhere in that function, and select "Graph view" from the tooltip that pops up. Now let's take a look at how this works.  
![help](http://i.imgur.com/CmKRbaC.png)  
**1. This shows the function name** in both mangled and unmangled form. Item::Item(int) has detailed info about the parameters (unmangled), and _ZN4ItemC2Ei is the mangled string, which is the one you'll need when hooking the function. (See "How mods work and what they look like")  
**2. Notice the MOV.W LR, #0x40.** The # means that this is a raw number, but as you can see IDA puts numbers in hexadecimal by default. Single click on the number (the 0x40), then hit the "h" key. This should convert the number to decimal (in this case 64).  
**3. This shows how a class vtable is grabbed through the assembly.** The line (a few above this one)  
`LDR R3, -(_ZTV4Item_ptr - 0x411B18)`   
Works with this line to store the Item vtable into register 3 (see some C++ tutorials on vtables). I just wanted to point this out so that the gray string on some lines make more sense.  
**4. This is a string.** This uses the same method as above to grab strings from their designated location in the disassembly. This string says "items-opaque.png", because it plugs that string into a function somewhere down the line to set the image that this item gets its icon from. (The MCPE file items-opaque.png found in the assets holds all of the item icons)  