# List
Currently there are implemented the following constraints:
* Less or equal
* Greater or equal
* Equal
* Multiple of
* Less than
* Greater than
* Not equal

***

# Less or equal
This is the basic constraint used to implement other base constraints.

### Usage
```
IMilpManager manager;
IVariable variable;
IVariable bound;
...
variable.Set<LessOrEqual>(bound);
or
manager.Set<LessOrEqual>(variable, bound);
```

### Details
Adds constraint that in the final solution `variable` is less or equal to `bound`. Works for every type of variable.

***


# Greater or equal
Implemented as a Less or equal constraint with bounds swapped.

### Usage
```
IMilpManager manager;
IVariable variable;
IVariable bound;
...
variable.Set<GreaterOrEqual>(bound);
or
manager.Set<GreaterOrEqual>(variable, bound);
```

### Details
Adds constraint that in the final solution `variable` is greater or equal to `bound`. Works for every type of variable. Implemented as:
```
bound.Set(ConstraintType.LessOrEqual, variable);
```

***


# Equal
Implemented as two Less or equal constraints.

### Usage
```
IMilpManager manager;
IVariable variable;
IVariable bound;
...
variable.Set<Equal>(bound);
or
manager.Set<Equal>(variable, bound);
```

### Details
Adds constraint that in the final solution `variable` is equal to `bound`. Works for every type of variable. Implemented as:
```
variable.Set<LessOrEqual>(bound);
bound.Set<LessOrEqual>(variable);
```

***


# Multiple of
Makes sure that one variable is a multiple of second variable.

### Usage
```
IMilpManager manager;
IVariable variable;
IVariable divider;
...
variable.Set<MultipleOf>(divider);
or
manager.Set<MultipleOf>(variable, divider);
```

### Details
Adds constraint that in the final solution `variable` is a multiple of `divider`. Works for every type of variable even for non-integer variables.

***


# Less than
Makes sure that variable is less than bound. Uses implementation of comparisons.

### Usage
```
IMilpManager manager;
IVariable variable;
IVariable bound;
...
variable.Set<LessThan>(bound);
or
manager.Set<LessThan>(variable, bound);
```

### Details
Adds constraint that in the final solution `variable` is less than `bound`. Depends on `IsLessThan` operation.

***


# Greater than
Makes sure that variable is greater than bound. Uses implementation of comparisons.

### Usage
```
IMilpManager manager;
IVariable variable;
IVariable bound;
...
variable.Set<GreaterThan>(bound);
or
manager.Set<GreaterThan>(variable, bound);
```

### Details
Adds constraint that in the final solution `variable` is greater than `bound`. Depends on `IsGreaterThan` operation.

***


# Not equal
Makes sure that variable is not equal to bound.

### Usage
```
IMilpManager manager;
IVariable variable;
IVariable bound;
...
variable.Set<NotEqual>(bound);
or
manager.Set<NotEqual>(variable, bound);
```

### Details
Adds constraint that in the final solution `variable` is greater than `bound`. Depends on `IsNotEqual` operation.