Adding a new block to MCPE is a bit complicated. There are so many times that you can get crashes and not even understand why. With a little bit of practice, you can be able to add any kind of block you want.
### Android  
The first thing you need to do is hook a few functions and fields. We'll go over these right now.  
* Tile constructor:* You'll need to use one of the Tile constructors that will initialize a new Tile for us. In most cases MCPE provides 3 of these on Android. You can hook either `Tile::Tile(int id)`, `Tile::Tile(int id, Material* material)`, or `Tile::Tile(int id, std::string name, Material* material)`. I'd suggest using the third one, because it will initialize the most data for us.
* Tile::tiles:* While this one isn't a function, it's still extremely important. This is a global list that holds all of the game's tiles. You'll need to add your tile to this list.
* TileItem::TileItem:* Upon creating our Tile, we also need to create a TileItem for it, which represents the Tile when holding it in hand or in the inventory.
* TileItem vtable:* We need to give our TileItem the proper vtable to prevent crashing.
* I18n::strings:* While this one isn't required, it's important enough if you don't want your block's name to look like tile.mytile.name.  
  
