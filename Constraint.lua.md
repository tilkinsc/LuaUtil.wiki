The purpose of the constraint class is to keep a value between two points. Example: a variable number will be kept either 2 or 8, or 2 or 8 itself.

###Note: Currently only supports numbers, not strings

## Fields

**Number Value** - *The value, in which is constrained by the fields* Min *and* Max, *the object maintains.*

**Number Min** - *The min value* Value *can be when metatable add, sub, mul, div, or moded.*
 
**Number Max** - *The max value* Value *can be when metatable add, sub, mul, div, or moded.*

***

## Constructor

**Constraint iLimit(Number m, Number va, Number ma)** - *m stands for minimum. va stands for value. ma stands for maximum. m is the minimum number the object will let the true value be. va is the default setting. ma is the maximum number the object will let the true value be.*

***

## Metatables (Constructor's returned table)

**__add, __sub, __mul, __div, __mod** - *All set the* Value *field to the value of calling the constrain function (see functions). The parameters are 1*Min* 2*Value*, with respective operator, used with whatever is being added 3*Max. Returns itself.*

***

## Functions

**Number constrain(Number m, Number v, Number ma)** - *Returns a number inbetween* m *and* ma. *The number returned is either* v *or if v is larger than ma,* ma *or v is smaller than m,* m.

***

## Enumerations

*This class has no enumerations.*

