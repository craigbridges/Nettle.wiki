The value of a property or the result of a function can be assigned to a variable. This gets added to the model and can then be used further down the template. The syntax for creating a variable declaration and assignment is:

```
{{var truncatedText = @Truncate("Here is some text to truncate.", 10)}}

{{truncatedText}}
```

Which would generate:

```
Here is so
```

Nested property paths can also be referenced with variables:

```
{{var today = GetDate()}}

{{today.Day}}
```

In addition to properties and functions, variables can also be assigned a string literal, number, boolean literal, boolean expression or another variable:

```
{{var pageTitle = "Nettle"}}
{{var vatRate = 20.0}}
{{var available = true}}
{{var expression = (vatRate >= 20 & available)}}
{{var heading = pageTitle}}
```

### Boolean Expressions
A boolean expression is an expression which evaluates to either true or false. A boolean expression must be wrapped in brackets. Nested expressions are supported through sub-bracketing. See [conditions](https://github.com/craigbridges/Nettle/wiki/Conditions) for more information.

## Reassigning Variables
A variable can be reassigned to any other value once it has been declared. The reassigned value type can be different to the original type (such as a string to a boolean). The following example demonstrates reassigning a variable:

```
{{var example = "Test"}}

{{example}}

{{reassign example = true}}

{{example}}

```

Which would generate the following output:

```
Test

True
```

## Variable Adjusters
Numeric variables can be quickly adjusted using the adjuster operands. Nettle current supports increment (++) and decrement (--) operands. For example:

```
{{var counter = 0}}
{{counter}}

{{counter++}}
{{counter}}

{{counter--}}
{{counter}}
```

Which would generate the following output:

```
0

1

0
```