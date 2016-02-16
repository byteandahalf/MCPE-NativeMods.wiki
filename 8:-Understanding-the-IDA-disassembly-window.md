Open up `Block::Block(std::string const&,int,Material const&)` from the functions window. This function is used for adding a new Block to MCPE. You should now see something like this in the IDA main window:  
![block_ctor](http://i.imgur.com/d2BTV3u.png)  

Let's take a look at this in more depth:  
![in_depth](http://i.imgur.com/OFNfmpq.png)  
**1.** This is the name of the function that you are looking at.  
**2.** This is an instruction. This is the code that makes the game work.  
**3.** This is a branch. This is represented as an `if/else` statement in C++ code. Under one condition, it will follow the green arrow to one node. Under the opposite condition(else), it will follow the red arrow.  
**4.** This is a call to an external function. These are usually represented with `BL [function name]`. In this case, it calls `std::string::append(std::string const&);`  