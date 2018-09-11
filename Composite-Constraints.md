Composite constraints represent constraints requiring additional settings. Most of them accept additional arguments representing the configuration.

# List
Currently there are implemented the following composite constraints:
* All different
* Cardinality
* Composite
* From set
* Not from set
* Special Ordered Set Type 1
* Special Ordered Set Type 2

***

# All different
Accepts set of variables and makes sure that in the solution they all have different values

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
...
a.Set<AllDifferent>(b, c);
or
manager.Set<AllDifferent>(a, b, c);
```

### Details
Accepts no additional options. Makes sure that all variables get different value in the solution.

***


# Cardinality
Accepts set of variables and makes sure that in the solution there are exactly `N` different values

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
...
a.Set<Cardinality>(parameters, b, c);
or
manager.Set<Cardinality>(parameters, a, b, c);
```

### Details
Accepts parameters of type `CardinalityParameters` representing the number of different values. Makes sure that in the solution there are exactly `N` different values

***

# Composite
Accepts one value and makes sure that its absolute value is a composite integer.

### Usage
```
IMilpManager manager;
IVariable a;
...
a.Set<Composite>(a);
or
manager.Set<Composite>(a);
```

### Details
Accepts no additional parameters.

***

# From set
Accepts variable and set of variables and makes sure that variable has a value from the specified set

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
...
a.Set<FromSet>(b, c);
or
manager.Set<FromSet>(a, b, c);
```

### Details
In the example: makes sure that `a` is equal to either `b` or `c`. Accepts no additional parameters. In general, makes sure that the first provided variable has the same value as one of the other variables.

***

# Not from set
Accepts variable and set of variables and makes sure that variable has different value than the other variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
...
a.Set<NotFromSet>(b, c);
or
manager.Set<NotFromSet>(a, b, c);
```

### Details
In the example: makes sure that `a` is not equal to `b` and not equal to `c`. Accepts no additional parameters. In general, makes sure that the first provided variable has different value than other provided variables.

***

# Special Ordered Set Type 1
Accepts set of variables and makes them Special Ordered Set Type 1 — exactly zero or one variable in the set will have non-zero value, all other variables will be equal to zero.

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
...
a.Set<SpecialOrderedSetType1>( b, c);
or
manager.Set<SpecialOrderedSetType1>(a, b, c);
```

### Details
Accepts no additional options. Makes sure that all variables create Special Ordered Set Type 1.

***

# Special Ordered Set Type 2
Accepts set of variables and makes them Special Ordered Set Type 2 — exactly zero, one, or two variables will have non-zero value, other variables will be equal to zero. If two variables are non-zero, they will be next to each other (according to order of passed parameters).

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
...
a.Set<SpecialOrderedSetType2>(b, c);
or
manager.Set<SpecialOrderedSetType2>(a, b, c);
```

## Details
Accepts no additional options. Makes sure that all variables create Special Ordered Set Type 2.

***