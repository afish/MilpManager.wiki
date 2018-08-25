# List
Currently there are implemented the following operations:
* Absolute value
* Addition
* Binary negation
* Conjunction
* Different values count
* Disjunction
* Division
* Equivalency
* Exclusive disjunction
* Exponentiation
* Factorial
* GCD
* Greatest power dividing variable
* Greatest power not above variable
* Is equal
* Is greater or equal
* Is greater than
* Is less or equal
* Is less than
* Is not equal
* Material implication
* Maximum
* Minimum
* Multiplication
* Negation
* Real division
* Remainder
* Subtraction
* Truncation

***


# Absolute value
Calculates absolute value of a variable

### Usage
```
IMilpManager manager;
IVariable a;
...
a.Operation<AbsoluteValue>();
or
manager.Operation<AbsoluteValue>(a);
```

### Details
Accepts exactly one argument. Calculates absolute value of provided variable, makes assumption about maximum possible value. See [Absolute value, maximum, minimum](https://blog.adamfurmanek.pl/2015/09/19/ilp-part-5/)

***

# Addition
Sums variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<Addition>(b);
or
manager.Operation<Addition>(a, b);
```

### Details
Sums variables. Works for all variables, requires at least one argument.

***


# Binary negation
Negates binary variable

### Usage
```
IMilpManager manager;
IVariable a;
...
a.Operation<BinaryNegation>();
or
manager.Operation<BinaryNegation>(a);
```

### Details
Negates binary variable. See [Boolean algebra](https://blog.adamfurmanek.pl/2015/08/22/ilp-part-1/)

***

# Conjunction
Calculates conjunction of binary variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<Conjunction>(b);
or
manager.Operation<Conjunction>(a, b);
```

### Details
Calculates conjunction of binary variables. See [Boolean algebra](https://blog.adamfurmanek.pl/2015/08/22/ilp-part-1/)

***


# Different values count
Returns number of different values within provided arguments

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<DifferentValuesCount>(b);
or
manager.Operation<DifferentValuesCount>(a, b);
```

### Details
Calculates number of different values within provided arguments. Makes assumption about highest possible value. See [Basic set operations](https://blog.adamfurmanek.pl/2015/11/28/ilp-part-15/)

***


# Disjunction
Calculates disjunction of binary variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<Disjunction>(b);
or
manager.Operation<Disjunction>(a, b);
```

### Details
Calculates disjunction of binary variables. See [Boolean algebra](https://blog.adamfurmanek.pl/2015/08/22/ilp-part-1/)

***


# Division
Performs integer division.

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<Division>(b);
or
manager.Operation<Division>(a, b);
```

### Details
Divides exactly two variables. Accepts the following input:

* Second parameter is constant — in that case solver uses division by constant provided by the solver implementation (which might come down to multiplication by constant)
* Otherwise solver calculates the result using multiplication, see [Division, remainder, exponentiation, roots](https://blog.adamfurmanek.pl/2015/09/05/ilp-part-3/)

Division by 0 is not supported, solver might return infeasible solution.

***


# Equivalency
Calculates equivalency of binary variables 

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<Equivalency>(b);
or
manager.Operation<Equivalency>(a, b);
```

### Details
Calculates equivalency of binary variables. See [Boolean algebra](https://blog.adamfurmanek.pl/2015/08/22/ilp-part-1/). Returns `true` when all arguments all equal.



***


# Exclusive disjunction
Calculates exclusive disjunction of binary variables 

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<ExclusiveDisjunction>(b);
or
manager.Operation<ExclusiveDisjunction>(a, b);
```

### Details
Calculates exclusive disjunction of binary variables. See [Boolean algebra](https://blog.adamfurmanek.pl/2015/08/22/ilp-part-1/). Returns `true` when there is odd number of `true` arguments passed.

***


# Exponentiation
Calculates exponentiation of two variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<Exponentiation>(b);
or
manager.Operation<Exponentiation>(a, b);
```

### Details
Raises `a` to the power of `b`. Accepts exactly two arguments. Calculates result when all variables are constant, or when all are non-negative integers. Defines `0` to the power of `0` as `1`. See [Exponentiation](https://blog.adamfurmanek.pl/2015/11/07/ilp-part-12/)

***


# Factorial
Calculates factorial

### Usage
```
IMilpManager manager;
IVariable a;
...
a.Operation<Factorial>();
or
manager.Operation<Factorial>(a);
```

### Details
Calculates factorial of a variable. It makes assumption about biggest possible result, accepts exactly one non-negative integer. See [Factorial](https://blog.adamfurmanek.pl/2015/11/14/ilp-part-13/)

***

# GCD
Calculates GCD (Greatest Common Divisor, HCF, Highest Common Factor)

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<GCD>(b);
or
manager.Operation<GCD>(a, b);
```

### Details
Accepts exactly two non-negative integer arguments. Calculates GCD of provided variables. See [Multiple and GCD](https://blog.adamfurmanek.pl/2015/10/10/ilp-part-8/)

***

# Greatest power dividing variable
Calculates greatest power dividing variable

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<GreatestPowerDividing>(b);
or
manager.Operation<GreatestPowerDividing>(a, b);
```

### Details
Accepts exactly two non-negative integers, second must be a non-zero constant. Calculates greatest  power of second argument dividing first argument.

***

# Greatest power not above variable
Calculates greatest power dividing variable

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<GreatestPowerNotAbove>(b);
or
manager.Operation<GreatestPowerNotAbove>(a, b);
```

### Details
Accepts exactly two non-negative variables, second must be a constant integer. Calculates greatest  power of second argument not greater than the first argument. If first argument is 0, operation returns 0.

***


# Is equal
Compares two variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<IsEqual>(b);
or
manager.Operation<IsEqual>(a, b);
```

### Details
Accepts exactly two arguments. Returns true when `a` is equal to `b`. See [Comparisons](https://blog.adamfurmanek.pl/2015/09/12/ilp-part-4/). Makes assumption about maximum possible value. Uses solver epsilon to compare real numbers only when needed.


***


# Is greater or equal
Compares two variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<IsGreaterOrEqual>(b);
or
manager.Operation<IsGreaterOrEqual>(a, b);
```

### Details
Accepts exactly two arguments. Returns true when `a` is greater or equal than `b`. See [Comparisons](https://blog.adamfurmanek.pl/2015/09/12/ilp-part-4/). Makes assumption about maximum possible value. Uses solver epsilon to compare real numbers only when needed.



***

# Is greater than
Compares two variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<IsGreaterThan>(b);
or
manager.Operation<IsGreaterThan>(a, b);
```

### Details
Accepts exactly two arguments. Returns true when `a` is greater than `b`. See [Comparisons](https://blog.adamfurmanek.pl/2015/09/12/ilp-part-4/). Makes assumption about maximum possible value. Uses solver epsilon to compare real numbers only when needed.



***

# Is less or equal
Compares two variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<IsLessOrEqual>(b);
or
manager.Operation<IsLessOrEqual>(a, b);
```

### Details
Accepts exactly two arguments. Returns true when `a` is less or equal than `b`. See [Comparisons](https://blog.adamfurmanek.pl/2015/09/12/ilp-part-4/). Makes assumption about maximum possible value. Uses solver epsilon to compare real numbers only when needed.



***

# Is less than
Compares two variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<IsLessThan>(b);
or
manager.Operation<IsLessThan>(a, b);
```

### Details
Accepts exactly two arguments. Returns true when `a` is less than `b`. See [Comparisons](https://blog.adamfurmanek.pl/2015/09/12/ilp-part-4/). Makes assumption about maximum possible value. Uses solver epsilon to compare real numbers only when needed.



***


# Is not equal
Compares two variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<IsNotEqual>(b);
or
manager.Operation<IsNotEqual>(a, b);
```

### Details
Accepts exactly two arguments. Returns true when `a` is not equal to `b`. See [Comparisons](https://blog.adamfurmanek.pl/2015/09/12/ilp-part-4/). Makes assumption about maximum possible value. Uses solver epsilon to compare real numbers only when needed.

***


# Material implication
Calculates material implication of binary variables 

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<MaterialImplication>(b);
or
manager.Operation<MaterialImplication>(a, b);
```

### Details
Calculates material implication of binary variables. See [Boolean algebra](https://blog.adamfurmanek.pl/2015/08/22/ilp-part-1/). Returns `false` when first argument is `true` and second is `false`, otherwise returns `true`. Accepts exactly two binary variables.

***



# Maximum
Calculates maximum of variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<Maximum>(b);
or
manager.Operation<Maximum>(a, b);
```

### Details
Accepts at least two arguments. Calculates maximum of provided variables, makes assumption about maximum possible value. See [Absolute value, maximum, minimum](https://blog.adamfurmanek.pl/2015/09/19/ilp-part-5/)

***



# Minimum
Calculates minimum of variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<Minimum>(b);
or
manager.Operation<Minimum>(a, b);
```

### Details
Accepts at least two arguments. Calculates minimum of provided variables, makes assumption about maximum possible value. See [Absolute value, maximum, minimum](https://blog.adamfurmanek.pl/2015/09/19/ilp-part-5/)

***


# Multiplication
Multiplies variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<Multiplication>(b);
or
manager.Operation<Multiplication>(a, b);
```

### Details
Multiplies variables. Accepts the following sets of at least one variable:

* All variables are constants — exact value is calculated using multiplication by constant provided by the solver implementation
* All variables are binary variables — conjunction is used to calculate exact value
* At most one variable is not constant — exact value is calculated using multiplication by constant provided by the solver implementation
* Otherwise multiplies variables using Unsigned magnitude decomposition and Minimum operation

The last case can give incorrect result: it uses solver's integer width in order to estimate highest possible value so it is prone to overflow. See [Multiplication](https://blog.adamfurmanek.pl/2015/08/29/ilp-part-2/), [Faster multiplication](https://blog.adamfurmanek.pl/2015/09/26/ilp-part-6/), and [Multiplication of negative numbers](https://blog.adamfurmanek.pl/2015/10/03/ilp-part-7/). Since this uses decomposition, it can give incorrect results for real variables.


***

# Negation
Negates variable

### Usage
```
IMilpManager manager;
IVariable a;
...
a.Operation<Negation>();
or
manager.Operation<Negation>(a);
```

### Details
Negates a variable (changes its sign). Works for all variables, requires exactly one argument.

***

# Real division
Performs real division

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<RealDivision>(b);
or
manager.Operation<RealDivision>(a, b);
```

### Details
Divides exactly two variables. Accepts the following input:

* Second parameter is constant — in that case solver uses division by constant provided by the solver implementation (which might come down to multiplication by constant)
* Otherwise solver calculates the result using multiplication, see [Division, remainder, exponentiation, roots](https://blog.adamfurmanek.pl/2015/09/05/ilp-part-3/)

Division by 0 is not supported, solver might return infeasible solution.

***


# Remainder
Calculates division remainder

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<Remainder>(b);
or
manager.Operation<Remainder>(a, b);
```

### Details
Divides exactly two variables and returns remainder. Accepts the same input as division.

***

# Subtraction
Subtracts two variables

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<Subtraction>(b);
or
manager.Operation<Subtraction>(a, b);
```

### Details
Subtracts two variables, works for all variables. Requires exactly two arguments.

***

# Truncation
Truncates variable to nearest integer towards zero

### Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
...
a.Operation<Truncation>(b);
or
manager.Operation<Truncation>(a, b);
```

### Details
Returns nearest integer with not greater absolute value. For integers returns arguments, for reals performs calculations.

***