# List
Currently there are implemented the following composite operations:
* Unsigned magnitude decomposition
* N-th elements
* Selection sort
* Counting sort
* Loop

***

# Unsigned magnitude decomposition
Decomposes non-negative integers into its binary form

## Usage
```
IMilpManager manager;
IVariable a;
...
IEnumerable<IVariable> decomposition = a.CompositeOperation(CompositeOperationType.UnsignedMagnitudeDecomposition);
or
IEnumerable<IVariable> decomposition = manager.CompositeOperation(CompositeOperationType.UnsignedMagnitudeDecomposition, a);
```

## Details
Decomposes non-negative value into bits. For instance: `12` after decomposition is `1100`. `decomposition.First()` is lowest bit (zero in this example). `Result.Count()` is equal to `manager.IntegerWidth`. Operation accepts exactly one argument, non-negative integer. It doesn't require additional parameters.

***


# N-th elements
Selects N-th from a set

## Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
NthElementsParameters parameters = new NthElementsParameters
{
    Indexes = new[] { 0, 2}
};
...
IEnumerable<IVariable> elements = a.CompositeOperation(CompositeOperationType.NthElements, parameters, b, c);
or
IEnumerable<IVariable> elements = manager.CompositeOperation(CompositeOperationType.NthElements, parameters, a, b, c);
```

## Details
Returns elements with specified indexes as they would appear in a sorted set. Elements are numbered 0-base, lower index means lower element. For instance, assume that `a = 7, b = 2, c = 4`. Selecting index `0` gives variable `b=2`, since this would be variable with index `0` after sorting. Operation accepts only integers, requires additional parameter with specified indexes. Operation handles duplicated elements.

***

# Selection sort
Sorts set using selection sort algorithm

## Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
...
IEnumerable<IVariable> elements = a.CompositeOperation(CompositeOperationType.SelectionSort, b, c);
or
IEnumerable<IVariable> elements = manager.CompositeOperation(CompositeOperationType.SelectionSort, a, b, c);
```

## Details
Sorts variables using selection sort algorithm. Accepts only integer variables, does not need additional parameters. Handles duplicated values. Elements are sorted in a non-decreasing order. Implemented as
```
manager.CompositeOperation(CompositeOperationType.NthElements, new NthElementsParameters {    
    Indexes = Enumerable.Range(0, variables.Lenth).ToArray() 
}, variables);
```


***


# Counting sort
Sorts set using counting sort algorithm

## Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
CountingSortParameters parameters = new CountingSortParameters {Values = new[]{integerValueA, integerValueB, integerValueC}};
...
IEnumerable<IVariable> elements = a.CompositeOperation(CompositeOperationType.CountingSort, parameters, b, c);
or
IEnumerable<IVariable> elements = manager.CompositeOperation(CompositeOperationType.CountingSort, parameters, a, b, c);
```

## Details
Sorts variables using counting sort algorithm. Accepts only integer variables, requires additional parameter specifying values which might occur in a set. Elements are sorted in a non-decreasing order. For instance: imagine that you want to sort variables and you know that all variables are less than ten, however, you do not know exact variables values. You should call the method in the following way:
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
CountingSortParameters parameters = new CountingSortParameters {Values = new[]{1, 2, 3, 4, 5, 6, 7, 8, 9}};
...
IEnumerable<IVariable> elements = manager.CompositeOperation(CompositeOperationType.CountingSort, parameters, a, b, c);
```
This will sort the set assuming that all values are not less than one and not greater than nine.

***


# Loop
Executes loop with up-front specified maximum number of iterations.

## Usage
```
IMilpManager manager;
IVariable a;
IVariable b;
IVariable c;
LoopParameters parameters = new LoopParameters
{
    MaxIterations = iterationsCount,
    Body = new Func<IVariable, IVariable[], IVariable>[]
    {
        operation1,
        operation2,
        operation3
    }
};
...
IEnumerable<IVariable> argumentsAndCounter = a.CompositeOperation(CompositeOperationType.Loop, parameters, b, c);
or
IEnumerable<IVariable> argumentsAndCounter = manager.CompositeOperation(CompositeOperationType.CountingSort, parameters, a, b, c);
```

## Details
Executes a loop with maximum specified number of iterations. Accepts any arguments as long as they conform to specified operations. Requires additional parameter with specified number of iterations and loop operations.

Every operation is specified as a `Func<IVariable, IVariable[], IVariable>`. First argument is a variable representing current iteration number. Second argument is an array of current values of parameters. N-th operation acts on N-th variable and needs to return its new value after iteration.

Loop is allowed to run at most specified number of iterations, however, it might run less iterations if it gives better solution.

Result is a collection of arguments and one more variable at the end, representing the loop counter.

## Example: Finding closes sum of consecutive integers
We want to sum consecutive integer `1+2+...+n` and find the sum which is as close to `19` as possible. We allow at most `10` iterations (so the total sum will not exceed `1+2+...+10`). The following code represents the solution:
```
IMilpSolver manager;
// At start our sum is equal to zero
IVariable sum = manager.FromConstant(0);

IEnumerable<IVariable> results = manager.CompositeOperation(CompositeOperationType.Loop, new LoopParameters
{
    // We execute at most 10 iterations
    MaxIterations = 10,
    Body = new Func<IVariable, IVariable[], IVariable>[]
    {
        // We have exactly one operation since we pass exactly one variable
        // `counter` represents looping variable, it will have consecutive values (`1, 2, ...`)
        // `vars` represents state of variables, in our example this is exactly one variable representing state of variable `sum` in this iteration
        // We need to return new value of `sum`, we simply add it to `counter`
        (counter, vars) => vars[0].Operation(OperationType.Addition, counter)
    }
}, sum);

// `results` contains two variables: `[sum, counter]`
sum = results.First();

// Now `sum` has a value after the loop
// We calculate the difference
IVariable difference = manager.Operation(OperationType.AbsoluteValue, sum.Operation(OperationType.Subtraction, manager.FromConstant(19)));

// Now let's optimize our program, we want to minimize the difference
manager.AddGoal("goal", difference.Operation(OperationType.Negation));
manager.Solve();

// After solving the problem we should end up with the following values:
// counter = 6
// sum = 21
// difference = 2

You might write this program in C++ as:
int sum = 0;
int difference = 19;
int counter = 0;
while(counter <= 10){
    int newSum = sum + counter + 1;
    if(abs(19 - newSum) < difference ){
        counter++;
        sum = newSum;
        difference = abs(19-sum);
    }else{
        break;
    }
}
```

## Example: Modifying integers as long as they are not equal

We have two variables. First one goes down from `18` with `2*counter` in each step, second one goes up from `0` with `counter` in each step. We want to loop as long as two variables are different.
```
IMilpManager manager;
// First variable (going down)
IVariable decreasing = manager.FromConstant(18);
// Second variable (going up)
IVariable increasing = manager.FromConstant(0);
// Multiplier in every setp
IVariable two = solver.FromConstant(2);

IVariable[] results = manager.CompositeOperation(CompositeOperationType.Loop, new LoopParameters
{
    // We have at most 10 iterations
    MaxIterations = 10,
    Body = new Func<IVariable, IVariable[], IVariable>[]
    {
        // We have two operations since we pass two arguments
        // First operation subtracts `2*counter` from the first variable
        (counter, vars) => vars[0].Operation(OperationType.Subtraction, counter.Operation(OperationType.Multiplication, two)),
        // Second operation adds `counter` to the second variable
        (counter, vars) => vars[1].Operation(OperationType.Addition, counter)
    }
}, decreasing, increasing).ToArray();

// After the loop `results` is `[decreasing, increasing, counter]`
// We extract our variables
decreasing = results[0];
increasing = results[1];

// Now we want to make sure that they meet somewhere in between
IVariable areEqual = decreasing.Operation(OperationType.IsEqual, increasing).Set(ConstraintType.Equal, solver.FromConstant(1));

// If you would try to solve the problem, the loop would take as many steps as it is required (but no more than 10) to make `increasing == decreasing`
// In our example it would be:
// counter = 3
// increasing = 6 (1 + 2 + 3)
// decreasing = 6 (18 - 2 - 4 - 6)

C++ code:
int decreasing = 18;
int increasing = 0;
for(int i=0;i<=10;++i){
    decreasing -= 2*i;
    increasing += i;
    if(decreasing == increasing){
        break;
    }
}
```

***