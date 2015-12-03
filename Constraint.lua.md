The purpose of the constraint class is to keep a value between two points. Example: a variable number will be kept either 2 or 8, or 2 or 8 itself.

#Note: Currently only supports numbers, not strings

## Fields

**<span class="prefix">Number</span> Value** - *The value, in which is constrained by the fields* Min *and* Max, *the object maintains.*

**<span class="prefix">Number</span> Min** - *The min value* Value *can be when metatable add, sub, mul, div, or moded.*
 
**<span class="prefix">Number</span> Max** - *The max value* Value *can be when metatable add, sub, mul, div, or moded.*

***

## Constructor

**<span class="prefix">Constraint</span> iLimit(<span class="prefix">Number</span> m, <span class="prefix">Number</span> va, <span class="prefix">Number</span> ma)** - *m stands for minimum. va stands for value. ma stands for maximum. m is the minimum number the object will let the true value be. va is the default setting. ma is the maximum number the object will let the true value be.*

***

## Metatables (Constructor's returned table)

**<span class="metamethods">__add, __sub, __mul, __div, __mod</span>** - *All set the* Value *field to the value of calling the constrain function (see functions). The parameters are 1*Min* 2*Value*, with respective operator, used with whatever is being added 3*Max. Returns itself.*

***

## Functions

**<span class="prefix">Number</span> constrain(<span class="prefix">Number</span> m, <span class="prefix">Number</span> v, <span class="prefix">Number</span> ma)** - *Returns a number inbetween* m *and* ma. *The number returned is either* v *or if v is larger than ma,* ma *or v is smaller than m,* m.
