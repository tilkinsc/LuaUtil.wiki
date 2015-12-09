
Two coordinates with functions which respresent positional space, size, or direction in a 2 dimensional grid. 


## Fields

**Number X** - *Axis X, which represents width or direction/position right.*

**Number Y** - *Axis Y, which represents height or direction/position forward. Sometimes Y, in 3D space, means up rather forward.*

***

## Constructor

**Vector2 new(Number X, Number Y)** - *'X' is assigned to field* X. *'Y' is assigned to field* Y.

***

## Metatables (Constructor's returned table)

**__index** - *If the index is 'unit', then it calculates the unit of the given vectors using the formula, X/Magnitude and Y/Magnitude. It returns a new Vector2. If the index is 'magnitude', then it calculates the hypotenuse of a theoritcal triangle made by X and Y, using output=sqrt(X * X + Y * Y).*

**__add, __sub, __mul, __div, __mod** - *Operates on the Vector object using respective signs.*

**__unm** - *Negates X and Y to -X and -Y.*

***

## Functions

**Vector2 lerpl(Vector2 goal, Number alpha)** - *Using Math.lerpl, returns a new vector which lay between this vector and goal. What dictates this distance is the alpha. The alpha is a normalized number(0-1). An alpha of 0.5 would be the midpoint between the two vectors. See Math.lerpl to see what it does.*

**Vector2 lerph(Vector2 goal, Number alpha)** - *See lerpl. The difference is it uses Math.lerph. See Math.lerph to see what it does.*

***

## Enumerations

*This class has no enumerations.*
