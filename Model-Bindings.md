# Model Bindings
These are essentially the properties contained in the model. A string representation of the properties value will replace the binding place holder. The syntax for using a model binding is:

```
{{Name}}
```

Nested properties are also supported:

```
{{User.Identity.Name}}
```

The dollar sign $ can be used to explicitly denote a property. This is useful when properties are referenced outside of bindings (such as a for loop) where the {{ and }} tags are not supported. 

```
{{$Name}} or {{$.Name}}
```

A single $ can be used to reference the scopes model. This is useful when inside a for loop where the collection is an array of strings.

```
{{each $.Names}}
	{{$}}
{{/each}}
```

Which would generate something like:

```
Craig
John
Simon
```

## Indexers
Model binding paths support indexers (similar to indexers in C#) for variables or properties that are collections. The index value must be a positive integer that is zero or larger. The following example demonstrates using an indexer:

```
{{$.Names[1]}}
```

Which given an array _Names = ["Craig", "John", "Simon"]_ would produce the following output:

```
John
```