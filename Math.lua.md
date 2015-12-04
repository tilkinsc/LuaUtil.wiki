
Assortment of math functions and constants to help with math related activities. Includes only things not native in Lua.


## Fields

*This class has no fields.*

***

## Constructor

*This class acts static. No instantiation necessary.*

***

## Metatables (Constructor's returned table)

*This class has no metatables.*

***

## Functions

**Number round(Number start, Number length)** - *Takes the* start * variable and rounds it to the place value of given* length * variable.* length * should be 1, 10, etc. Returns the result.*

**Number lerpl(Number start, Number ending, Number alpha)** - *Uses a low operation-count(3), ungarenteed to be 1, number that is linear interpolated between the two given variables,* start *and* ending*.* alpha *will dictate the number between the two.* alpha * = 1, returned value would be* ending*. alpha = 0, returned value would be* start*. 0.5 would be half between.*

**Number lerph(Number start, Number ending, Number alpha)** - *See lerpl. Instead of having a low operation count(3), it has a high one(4). However, this function makes sure* alpha *= 1 returns* ending *unlike lerpl.*

**Number pythag(Number x, Number y)** - *Using Pythagorean's Theorem sqrt(x^2 + y^2), calculates the distance between the two given numbers* x *and* Y*.*

**Number sum(Number start, Tuple ...)** - *For each element in the tuple, adds it to the* start *number. Returns this difference value.*

**Number diff(Number start, Tuple ...)** - *For each element in the tuple, subtracts it from the* start *number. Returns this difference value.*

**Number mean(Tuple ...)** - *Takes the contents of the tuple and finds the mean of the values, or average. Average is all elements added together divided by the number of elements added. Returns this number.*

**Number median(Tuple ..., boolean middle)** - *Takes the contents of the tuple and finds the median of the values, or middle value. It will sort the tuples elements into a new table and check for the middle. If the given length of the tuple is even, will return the average of the two middle ones.* middle *will prevent this averaging.*

**Number mode(Tuple ...)** - *Takes the contents of the tuple and finds the mode of the values, or most common number. Returns this number*

***

## Enumerations

**const** - *Assortment of math constants. Only useful if you are doing an application you know what the abbreviations mean.*  
byte = 8  
word = 16  
dword = 32  
qword =  64  
pi = 3.141592653  
pi2 = pi * 2  
euler = 2.718281828  
masch = 0.577215664  
gold = 1.618033988  
igold = 0.618033988  
silver = 2.414213562  

