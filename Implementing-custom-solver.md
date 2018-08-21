# Implementing custom solver

In order to implement custom solver using `IMilpManager` you can either implement everything on your own or use `MilpManager`/`MilpSolver`/`PersistableMilpSolver` and implement only few necessary methods. I describe both approaches, however, I suggest using the latter as it is much easier. You can find different implementations on GitHub:
* Using Microsoft Solver Foundation: https://github.com/afish/MsfMilpSolver
* Using CPLEX .NET API: https://github.com/afish/CplexMilpSolver
* Using P/Invoke bindings for LpSolve: https://github.com/afish/LpSolveMilpSolver
* Using Google or-tools wrapper for linear solver: https://github.com/afish/OrToolsMilpSolver
* Using Gurobi .NET API: https://github.com/afish/GurobiMilpSolver

# General idea

You need to implement basic operations: creating variables with different types, adding constraints, performing basic calculations (addition, negation etc). All other operations are handled by `MilpManager` and are provided for you for free. Since you provide implementation for basic things it is up to you how exactly you implement them, `MilpManager` is only responsible for calling them in a way that guarantees the mathematical correctness.

# Creating custom variable
First, you need to create your own implementation of `IVariable` interface. This represents any variable in solver or any temporary calculation. Let's analyze an example: [https://github.com/afish/CplexMilpSolver/blob/master/Implementation/CplexVariable.cs](https://github.com/afish/CplexMilpSolver/blob/master/Implementation/CplexVariable.cs)
First, `CplexVariable` is marked as `Serializable`. This is required because CPLEX solver supports serialization of a model and we need to be able to store the variable in file. Next, `CplexVariable` has properties specified in the `IVariable`:
* `IMilpManager MilpManager { get; set; }` — this is an instance of a solver which handles the variable
* `Domain Domain { get; set; }` — domain of variable (whether it is negative, positive, binary, integer, real, etc)
* `string Name { get; set; }` — name of the variable, useful when we want to find the variable by name or store it in file
* `double? ConstantValue { get; set; }` — constant value, required for calculations
* `string Expression { get; set; }` — string representation of an expression, useful when debugging
* `ICollection<string> Constraints { get; }` - string representation of constraints

What's more, `CplexVariable` has other properties necessary to save and load model:
* `public INumExpr Var { get; set; }` — this is internal representation of an expression used by CPLEX solver
* `public CplexIndex Index { get; set; }` — this is internal index of a variable in CPLEX solver
These two properties are necessary to implement operations using CPLEX solver. Since every solver uses different API, it is you who needs to take care of implementing the details.


# Method 1: Using base implementations

You need to chose base class, create settings class for dependency injection (not required but highly recommended), and implement operations.

### Choosing base class

As you can see, there are quite a few methods which needs to be implemented by your solver. Since you probably don't need to override every single piece of logic, it might be a good idea to inherit from existing implementation and override only things you need to take care by yourself.
There are three base classes: `MilpManager`, `MilpSolver` and `PersistableMilpSolver`. Your base class depend on the features you can support. If your solver can solve the problem (calculate the solution and return results), inherit from `MilpSolver`. If you can save the model and load it later, use `PersistableMilpSolver`. If you can create model only, use `MilpManager`.

### Creating settings class

See [https://github.com/afish/CplexMilpSolver/blob/master/Implementation/CplexMilpSolverSettings.cs](https://github.com/afish/CplexMilpSolver/blob/master/Implementation/CplexMilpSolverSettings.cs)

This class needs to inherit from `MilpManagerSettings` and that's all. However, you probably need to initialize solver somehow so you should give your user a chance to inject the solver. MilpManager library merely calls solver to create constraints and variables, actual binding should be as simple as possible. If the client wants to configure solver differently or reuse it after adding constraints, we should allow this. That's why `CplexMilpSolverSettings` has two constructors: one initializing Cplex, other one getting preinitialized instance provided by the client.

### Implementing operations

There are multiple methods to implement, most of them are trivial.

##### `protected abstract IVariable InternalFromConstant(string name, int value, Domain domain)`
##### `protected abstract IVariable InternalFromConstant(string name, double value, Domain domain)`
These two methods are called for creating constant values. Solver takes care of setting the domain, name, value, etc. You only need to initialize your internal structures and return variable representing the value.

##### `protected abstract IVariable InternalCreate(string name, Domain domain)`
This method is called by the solver when it needs to create a variable. You don't need to set the name or domain, you just need to create the variable in your solver.

##### `protected abstract IVariable InternalSumVariables(IVariable first, IVariable second, Domain domain)`
##### `protected abstract IVariable InternalNegateVariable(IVariable variable, Domain domain)`
##### `protected abstract IVariable InternalMultiplyVariableByConstant(IVariable variable, IVariable constant, Domain domain)`
##### `protected abstract IVariable InternalDivideVariableByConstant(IVariable variable, IVariable constant, Domain domain)`
These methods are called for particular basic calculations. Just like before, you don't need to take care of setting constant values, domains etc. All you need to do is perform actual calculation and return the result.


##### `public abstract void SetLessOrEqual(IVariable variable, IVariable bound)`

This method is used to add constraint `variable <= bound`. You need to add this constraint to the model, all the bookkeeping is done by the base class. You can also override methods for setting constraints `GreaterOrEqual` and `Equal` - this is not required but can make model shorter.

That's it! Your basic implementation is done, now you can use the library to create sophisticated models! However, we might want to try to solve the models with our solver. We can either do this by directly interacting with the solver provided through settings, or expose methods for doing so. Those are:

#### `protected abstract void InternalAddGoal(string name, IVariable operation)`
Method responsible for adding goal.

##### `public abstract void Solve()`
##### `public abstract double GetValue(IVariable variable)`
##### `public abstract SolutionStatus GetStatus()`
These methods are responsible for solving problem, getting its status, and returning values.

That's all. Now your client can use the solver to create model and solve it. We might want to expose functionality for saving the model (so it can be uploaded and solved in cloud) and loading it later:

##### `protected abstract object GetObjectsToSerialize()`
This method is called during serialization. You can return any object you want to be serialized using `BinarySerializer`. Of course, make sure that the object you return is marked as `Serializable`.

##### `protected abstract void InternalDeserialize(object o)`
This method is called during deserialization. `o` represents object which you returned in `GetObjectsToSerialize`.

##### `protected abstract void InternalLoadModelFromFile(string modelPath)`
This method is called when loading problem from file. In here you only need to load problem, you can set all your internal structures in `InternalDeserialize`.

##### `public abstract void SaveModel(SaveFileSettings settings)`
In this method you need to export problem for given settings.

You can also implement other instances of `IModelSaver<T>` and `IModelManager<T>` interfaces to export different saving/loading functionality. Up to you.

As you can see, most of the logic is implemented by base classes. However, if you want to override any method, you can do it easily. Please be careful and try to not break existing logic.

### How do I override calculator?

In base class you can find dictionaries for all operations. Simply modify the value for given key and add any calculator you want. All calculators are public and non-sealed so you can inherit from them and override logic you want.



# Method 2: Implementing interfaces

There are two interfaces which you can utilize to implement your solver. First one is `IMilpManager` interface and gives abstraction for the following things:

### Implementing `IMilpManager`

##### `int IntegerWidth { get; }` 
Represents the size of an integer representation (which means that any integer is in range `[(-2^IntegerWidth)-1; (2^IntegerWidth) - 1])`. This is required for operations like multiplication

##### `int IntegerInfinity { get; }`
Represents infinite value, which should be at least 16*2^IntegerWidth+1

##### `int MaximumIntegerValue { get; }`
Represents maximum achievable integer value (2^IntegerWidth - 1)

##### `double Epsilon { get; }`
Represents solver epsilon (precision when working with real numbers). This value is not propagated to solver's implementation, it is used only when creating constraints.

##### `MilpManagerSettings Settings { get; }`
Represents settings used by the manager

##### `IVariable FromConstant(int value)`
This method should create a variable from a constant value, set correct domain (BinaryConstantInteger for values 0 and 1, PositiveOrZeroConstantInteger for non-negative values, AnyConstantInteger for other values), set constant value, and set any name (since the variable is unnamed). You are not required to create an actual variable in your solver.

##### `IVariable FromConstant(double value)`
This method should do the same as `FromConstant(int)`, however, the domain should be set to Real (not Integer).

##### `IVariable FromConstant(int value, Domain domain)`
This method should do the same as `FromConstant(int)`, however, the domain should be set to `domain`.

##### `IVariable FromConstant(double value, Domain domain)`
This method should do the same as `FromConstant(double)`, however, the domain should be set to `domain`.

##### `IVariable Create(string name, Domain domain)`
This method creates any non-constant variable named `name` with domain `domain`. This method MUST create a variable in a solver.

#### `IVariable CreateAnonymous(Domain domain)`
This method creates any non-constant variable for given domain. This method MUST create a variable in a solver.

#### `IVariable Create(string name, IVariable value)`
This method should create a variable for existing value. This method MUST create a variable in a solver. This method is used to materialize any temporary computation. For instance, imagine that someone performed calculations on constant values. Since constant values do not require physical representation in a solver, the result might not be stored in an MPS file when serializing the model. This method is responsible for creating a variable which is stored in an MPS file (even though its value can be calculated without solving the problem).

##### `IVariable Create(IVariable value)`
The same as before, only no name this time.

##### `IVariable SumVariables(IVariable first, IVariable second, Domain domain)`
In this method you need to perform actual addition. `first` and `second` are addition arguments, `domain` is a domain of a result. So you need to create a variable, set its domain to `domain`, set its constant value to sum of constant values of arguments, set text representation of an expression, add any logic required by your solver to perform actual calculation, and return the variable representing the result.

##### `IVariable NegateVariable(IVariable variable, Domain domain)`
In this method you need to negate variable.

##### `IVariable MultiplyVariableByConstant(IVariable variable, IVariable constant, Domain domain)`
In this method you need to multiply variables. You can be sure that `constant` represents real constant.

##### `IVariable DivideVariableByConstant(IVariable variable, IVariable constant, Domain domain)`
In this method you need to perform division.

##### `void SetLessOrEqual(IVariable variable, IVariable bound)`
In this method you need to add an `LE` constraint.

##### `void SetGreaterOrEqual(IVariable variable, IVariable bound)`
In this method you need to add a `GE` constraint.

##### `void SetEqual(IVariable variable, IVariable bound)`
In this method you need to add an `EQ` constraint.

##### `IVariable Operation<TOperationType>(params IVariable[] variables)`
This method is responsible for calculating the result of an operation for given variables. You need to take care of domains, multiple arguments, and all other stuff. You need to return a variable representing the result of an operation.

##### `IVariable Set<TConstraintType>(IVariable left, IVariable right)`
This method is reponsible for adding constraint. You should return `left` as a result to allow chaining constraints like `a.Set(ConstraintType.LessOrEqual, solver.FromConstant(0)).Set(ConstraintType.GreaterOrEqual, solver.FromConstant(-5))`

##### `IEnumerable<IVariable> CompositeOperation<TCompositeOperationType>(params IVariable[] variables)`
This method is responsible for calculating any composite operation. Once again, you need to take care of all variables, domains, etc.

##### `IEnumerable<IVariable> CompositeOperation<TCompositeOperationType>(ICompositeOperationParameters parameters, params IVariable[] variables)`
This method is responsible for calculating composite operation with parameters.

##### `IVariable Set<TCompositeConstraintType>(IVariable left, params IVariable[] variables)`
This method is responsible for setting composite constraint.

##### `IVariable Set<TCompositeConstraintType>(ICompositeConstraintParameters parameters, IVariable left, params IVariable[] variables)`
This method is responsible for setting composite constraint with parameters.

##### `IVariable MakeGoal<TGoalType>(params IVariable[] variables)`
This method accepts variable and returns new variable representing goal based on passed input. Returned variable needs to be added to goal explicitly using `AddGoal` method.

As you can see, these are only basic operations. You can of course use any calculation logic you like, however, if you do not conform to contracts something wrong might happen.
You probably notice that there is no method for solving the problem or storing it in file. In order to do that, you need to implement another interface.

### Implementing `IMilpSolver` interface

This interface specifies the following operations:

##### `void AddGoal(string name, IVariable operation)`
This method is responsible for adding maximize goal for value `operation`. It is up to you whether you support multiple goals or throw some exception.

##### `string GetGoalExpression(string name)`
This method is responsible for returning text representation of a goal.

##### `IVariable GetByName(string name)`
In this method you should return instance of `IVariable` for given variable name. You should not return null.

##### `IVariable TryGetByName(string name)`
This method is for retrieving variable for given name, however, you are allowed to return null.

##### `void Solve()`
In this method you should do any magic and solve the problem.

##### `double GetValue(IVariable variable)`
This method is responsible for returning value of a variable after solving the problem.

##### `SolutionStatus GetStatus()`
This method should return the status of a solution (whether it is feasible, optimal etc).

### Implementing `IModelSaver<TSettings>` interface

##### `void SaveModel(TSettings settings)`
In this method you need to store problem in a medium specified by settings. It is up to you which formats you support and which extensions you recognize.

### Implementing `IModelManager<TSettings>` interface

##### `void SaveSolverData(Stream solverData)`
This method allows you to store any data required by your solver to be able to load problem later. Since you probably need some additional data (like internal values from your solver), you can store them here. You can use any format you prefer.

##### `void LoadModel(TSettings settings)`
This method is required for loading existing problem which you exported before. You can here load problem, deserialize your internal structures, fix any references etc.

Since there are very different solvers and every one of them uses different API and different algorithms, it is hard to come up with universal API for all of them. These methods give only basic control over the solver, so it might be a good idea to give your user an option to access the solver directly so it can obtain all needed values.

### How do I use existing calculator?

Calculators for all operations and constraints are public and non-sealed. They also have no dependencies, basically they are pocos with some logic. In order to use a calculator you only need to create it using `new` and you are good to go.
If you want to override some logic, you can inherit from any calculator you want.