
The player class was designed to hold all data associated with a Player, given any circumstance. It explicitly should not contain functions that aren't treated as lambda retrieve functions. This data is structured into 3 field spaces: A static-keyed one, a non-static keyed one, a number-only, non-static keyed one for stats. To fully utilize this class, be sure to use the 'statics' variable in the constructor, as you can't take accurate measurements of the field spaces without hassle and reduce the amount you pop the metatable function.

### Note: Uses a dynamic field space.

***

## Fields

**Dictionary<String, Any> Data** - *A, starting blank, dictionary that holds any value that isn't static. Dictionary is indirectly indexed, per metatable.*

**Dictionary<String, Number> Stats** - *A dictionary that holds integer values only. Dictionary is indirectly indexed, per metatable.*

***

## Constructor

**Player new(Dictionary<String, Any> statics, Dictionary<String, Number> stats)** - *'statics' is a dictionary whose keys + values are amended to* Fields*, static meaning the keys don't change. 'stats' gets set to the* Stats *field, a table whose keys resolve to numbers.*

***

## Metatables (Constructor's returned table)

**__index** - *If the key was found in Stats, return the index found. else check the Data for the same key. Stats trump Data, logically.*

***

## Functions

**Array<String> GetDataIndexes(self)** - *Returns an array of strings which are the keys from* Data.

**Array<String> GetStatsIndexes(self)** - *Returns an array of strings which are the keys from* Stats.

**Number GetTotalStats(self)** - *Returns all the values of* Stats *summed.*

***

## Enumerations

*This class does not have enumerations.*