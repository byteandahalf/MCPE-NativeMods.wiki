The way a native mod works is by doing something called hooking. Here I will go in depth about hooking.  
Every program is made up of code. Every app, game, widget, is made of computer code that someone wrote somewhere.
Android apps are written in Java code, but you can also use native code, C or C++ (hence why these C++ mods are called native mods). iOS apps are written in Objective-C and more recently Swift, but you can, again, use C or C++ code. People often think, due to ModPE, that MCPE uses JavaScript code. This is not actually true in any way, in fact JavaScript is in a whole 'nother ball field than game development. Now, there is a library called MobileSubstrate. Heard of it? What if I told you that it's also called Cydia. Now have you heard of it? I'll bet you iOS users have. What this library does is allows programmers to make something called a tweak. What these tweaks do is modify the code of some other app. MobileSubstrate is a very useful library, because even though other people's apps are closed sourced and can't be modified by others, with a little bit of reverse engineering skills and MS, you can rewrite other people's apps however you want. This is how it works:  
As MCPE runs, of course its code is constantly being run through and all of its 13,000 functions are being called and what not. For instance, when you hit a block with an item in the game, the game has a function to handle it called GameMode::useItemOn(). This handles what will happen depending on the GameMode, such as the Nether Reactor only activating in Survival Mode. The way MS works is that it will let us "hook" another program's (in this case MCPE) functions, and rewrite them how we want. So in our Substrate mod, we can hook that GameMode::useItemOn function, and replace it with our own function, so every time the game calls that function (whenever we tap something) substrate will intercept the call for us and send it to our own code, where we can make something else happen. This is how the function useItem in ModPE works. Substrate will also let us call functions from another app without necessarily replacing it. This is how ModPE does Level.explode, for instance. You're not replacing what the game does when there is an explosion, but you're just calling the game's explode function and doing what it would normally do. With these two actions combined, you can literally mod just about anything in the game. Let's look at one of these hooks:  
![hook](http://i.imgur.com/pT3zUZf.png)  
You might be thinking: "What the heck is that long string there???"  
Well, that can't go without a long explanation. The way that substrate hooks another app's functions is by importing that app's library. In the case of MCPE mods, we import the libminecraftpe.so library, or minecraftpe on iOS. That's the main C++ code (compiled of course, so we can't read it) of the respective apps, where all of the game's action takes place. What substrate does is import that library, then when our code asks for a function's mangled string (that long string you saw. It has to be mangled because substrate doesn't understand full names and parameters, like Common::getGameVersionString(void)) in that library, that's the function that substrate will hook, and replace with our function. You need to understand mangled strings in order to mod, really. Don't worry though, IDA will give you these mangled strings. For the sake of instant macaroni, I'll explain them anyway.  
You see a function in MCPE's lib you want to hook, let's say it was GameMode::useItemOn. IDA has that function like this:  
`GameMode::useItemOn(GameMode* this, Player&, ItemInstance*, TilePos const&, signed char, Vec3 const&)`  
Now to mangle this name, just do this:  
  
1. Start off with _ZN for Android or __ZN for iOS.  
2. Add the length of the class name. Here, GameMode is 8 letters long. (_ZN8)  
3. Now add the class name. (_ZN8GameMode)  
4. Now add the length of the function name. Here, useItemOn is 9 letters. (_ZN8GameMode9)  
5. Now add the function name. (_ZN8GameMode9useItemOn)  
6. Now add a capital E. This queues the start of the parameters. (_ZN8GameMode9useItemOnE)  
7. Now add the parameters using the following key:  
* If the parameter is a pointer (has a *), then add P, then the length of the name, then the name. (P4Item)
* If the parameter is a const (has the word const) add a K, the length of the name, then the name. (K4Item)
* If the parameter is a reference (has an &) add an R, the length of the name, then the name (R6Player)
* If the parameter is a const reference (has const and a &): RK + length of name + name (RK4Vec3)
* If the parameter is an int, add an i. For floats add f. For bools add b. For chars add a.  
* If the parameter is none of the above and just a class name (like ItemInstance): name length + name (12ItemInstance)  
  
Here is a parameter example:  
`(Item*, Level*, const Player&, int, float, bool, float, float, int)`  
`// EP4ItemP5LevelRK6Playerifbffi`    
  
Now if you're only going to call a function of MCPE's and not hook and replace one, you can do it like this:  
![call](http://i.imgur.com/7ERfTTO.png)  
  
Now let's put these together and make an explosion wherever you tap:  
![final](http://i.imgur.com/OzsgmZT.png)  
This is too complicated for a lot of you to understand now, but it demonstrates both hooks and calls being used at the same time.