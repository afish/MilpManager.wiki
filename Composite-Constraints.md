Composite constraints represent constraints requiring additional settings. Most of them accept additional arguments representing the configuration.

# List
Currently there are implemented the following composite constraints:
* All different
* N different
* From set
* Not from set

***

# All different
Accepts set of variables and makes sure that in the solution they all have different values

## Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
...
a.Set(CompositeConstraintType.AllDifferent, null, b, c);
or
manager.Set(CompositeConstraintType.AllDifferent, a, b, c);
```

## Details
Accepts no additional options. Makes sure that all variables get different value in the solution.

***


# N different
Accepts set of variables and makes sure that in the solution there are exactly `N` different values

## Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
NDifferentParameters parameters = new NDifferentParameters(numberOfDifferentValues);
...
a.Set(CompositeConstraintType.AllDifferent, parameters, b, c);
or
manager.Set(CompositeConstraintType.NDifferent, parameters, a, b, c);
```

## Details
Accepts parameters of type NDifferentParameters representing the number of different values. Makes sure that in the solution there are exactly N different values

***

# From set
Accepts variable and set of variables and makes sure that variable has a value from the specified set

## Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
...
a.Set(CompositeConstraintType.FromSet, null, b, c);
or
manager.Set(CompositeConstraintType.FromSet, null, a, b, c);
```

## Details
In the example: makes sure that `a` is equal to either `b` or `c`. Accepts no additional parameters. In general, makes sure that the first provided variable has the same value as one of the other variables.

***

# Not from set
Accepts variable and set of variables and makes sure that variable has different value than the other variables

## Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
...
a.Set(CompositeConstraintType.NotFromSet, null, b, c);
or
manager.Set(CompositeConstraintType.NotFromSet, null, a, b, c);
```

## Details
In the example: makes sure that `a` is not equal to `b` and not equal to `c`. Accepts no additional parameters. In general, makes sure that the first provided variable has different value than other provided variables.

***