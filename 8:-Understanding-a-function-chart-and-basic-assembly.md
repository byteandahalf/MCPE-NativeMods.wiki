Let's look at the subroutine for the Item::Item constructor from the last tutorial. Double click on this function in the functions window. This will bring up either this  
![text](http://i.imgur.com/gN0Ce9s.png)  
or this  
![graph](http://i.imgur.com/vZefdAi.png)  
If you see the former (text view), you'll need to switch to graph view. Right click anywhere in that function, and select "Graph view" from the tooltip that pops up. Now let's take a look at how this works.  
![help](http://i.imgur.com/CmKRbaC.png)  
**1. This shows the function name** in both mangled and unmangled form. Item::Item(int) has detailed info about the parameters (unmangled), and _ZN4ItemC2Ei is the mangled string, which is the one you'll need when hooking the function. (See "How mods work and what they look like")