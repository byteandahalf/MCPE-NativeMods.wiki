Adding a new block to MCPE is a bit complicated. There are so many times that you can get crashes and not even understand why. With a little bit of practice, you can be able to add any kind of block you want.
# Android  
The first thing you need to do is hook a few functions and fields. We'll go over these right now.  
* Tile constructor:* You'll need to use one of the Tile constructors that will initialize a new Tile for us. In most cases MCPE provides 3 of these on Android. You can hook either `Tile::Tile(int id)`, `Tile::Tile(int id, Material* material)`, or `Tile::Tile(int id, std::string name, Material* material)`. I'd suggest using the third one, because it will initialize the most data for us.
* Tile::tiles:* While this one isn't a function, it's still extremely important. This is a global list that holds all of the game's tiles. You'll need to add your tile to this list.
* TileItem::TileItem:* Upon creating our Tile, we also need to create a TileItem for it, which represents the Tile when holding it in hand or in the inventory.
* TileItem vtable:* We need to give our TileItem the proper vtable to prevent crashing.
* I18n::strings:* While this one isn't required, it's important enough if you don't want your block's name to look like tile.mytile.name.  
  
### Hooking teh stuffs  
For info on hooking, see [Making our first mod](https://github.com/byteandahalf/MCPE-NativeMods/wiki/9:-Making-our-first-mod).  
  
At the top of our mod file we should have our pointers:  
`static void (*Tile$Tile)(Tile*, int, std::string const&, void*); // The void`  
`// represents the Material*`  
`static void (*TileItem$TileItem)(Item*, int); // When making a pointer name for a`  
`//  function, just use the name of the function, but replace the :: with a $`  
`static Tile** Tile$tiles;`  
`static void** TileItem$vtable;`  
`std::map <std::string, std::string>* I18n$strings;`  
  
And that's it. Now we need to go into our JNI_OnLoad initializer and add the hooks:  
![hooks](http://i.imgur.com/2UTVf6Z.png)  