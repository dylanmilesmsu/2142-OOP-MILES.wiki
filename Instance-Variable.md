An instance variable is a variable declared within a class that isn't static. Every time you instantiate a new instance of that class, you also instantiate a new copy of all the **instance variables** that reside inside the class. Once that object goes out of scope, all the member variables get purged from memory. 

source: me lol
example:
```
class criticals {
//THESE ARE INSTANCE VARIABLES
//REALLY ANYTHING IN HERE THAT DOESN'T SAY "STATIC" IS
int waitALittleBit;
bool bounce;
 };
```