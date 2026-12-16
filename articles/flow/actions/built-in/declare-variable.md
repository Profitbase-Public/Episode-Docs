# Declare variable

Declares a variable to store data while the Flow is executing.
- A variable has a name, type and optioanly an initial value
- You can declare as many variables as you want
- A variable can be either `global` or `local` (default). A `local` variable can only be used within the `scope` it is declared in. A `global` variable can be used in the entire Flow, both within [Functions](function.md) and Extension flowcharts
- A variable cannot be referenced unless it is assigned a value. (It will not appear in variable selectors, for example, if you try to use it as an argument to a [Function](function.md)). Note that this is true for both `global` and `local` variables
- see below for actions changing the values

</br>

![Declare Variable sample](../../../../images/flow/declare_variable-2.png)

**Example** ![Example](../../../../images/strz.jpg)  
This flow counts files in an [Azure Files share](../azure-files/get-share-items-info.md). It declares and initializes a counter, lists the available file items, loops through the returned collection, [increments](./increment-value.md) the counter once per item, and [returns](./return.md) the final total.


[Read more about variables in .NET here](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/variables)


## Properties

| Name            | Required | Description |
|-----------------|-----------|------------|
| Variable Name   | No | The name of the variable. |
| Required        | No | The type of data the variable holds. |
| Initial Value   | No | A value or a C# expression to initialize the variable. |
| Global          | No | Indicates whether the variable is global (default is not). |
| Description     | No | A brief description of the variable's purpose. |

## Returns

This action does not return anything, but the variable is awailable for other nodes depending on datatype, if it has a value, or if it global.


## Assosiated actions

- [Set variable](./set-variable.md)
- [Increment](./increment-value.md) or [Decrement](./decrement-value.md) vaulue
- [Functions](./function.md) can update global values
- See also [Declare Variables](./declare-variables.md)