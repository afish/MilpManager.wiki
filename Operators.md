Package MilpOperators wrapper provides an extension method called `Wrap` which converts `IVariable` to `VariableWrapper`. The latter overloads operators so you can do the following:

* `+` is `Operation.Addition`
* `-` is `Operation.Subtraction`
* `*` is `Operation.Multiplication`
* `/` is `Operation.Division`
* `%` is `Operation.Remainder`
* `^` is `Operation.ExclusiveDisjunction`
* `&` is `Operation.Conjunction`
* `|` is `Operation.Disjunction`
* `<` is `Operation.IsLessThan`
* `>` is `Operation.IsGreaterThan`
* `<=` is `Operation.IsLessOrEqual`
* `>=` is `Operation.IsGreaterOrEqual`
* `==` is `Operation.IsEqual`
* `!=` is `Operation.IsNotEqual`

Please remember that comparison operators perform comparison and not add constraints! In order to add constraint you can use `MakeTrue` or `MakeFalse` extension methods.