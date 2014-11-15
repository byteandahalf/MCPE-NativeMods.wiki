Now, although there are over 12,000 functions in MCPE that are _available_ to modders, not all of them can be modded. There are a few factors that prevent some functions from being modded:


* **Some functions have names that are too short:** Substrate actually has, for whatever reason, trouble hooking functions that have short names, though not many have this issue. This can sometimes be worked around by direct vtable replacement.

* **Some functions are weak:** Now what exactly this means I don't know, but if a function seen has the word WEAK next to its name, it cannot be normally hooked, though there is a way around this.

* **Some functions have stripped symbols:** Some functions that the game uses have stripped symbols. This means that the modders can't identify the function, because its name will simple read sub_xxxxxx. These functions can still be hooked, but it takes a bit of work to identify them.

* **Some functions are inlined:** This is the worst whammy of all. Mojang (or is it Microsoft? ;)) compiles the game with certain flags that will cause alot of functions to be inlined, which means that the function will be deleted completely, and all of its code is added in place of each of its calls. This is a limitation that is impossible to reverse and hard to workaround. **Keep in mind this limitation is much worse in the iOS version**