Nettle supports partial rendering with registered templates. A template can be registered as follows:

```c#
var partialContent = @"Partial content...";
var compiler = NettleEngine.GetCompiler();

// NOTE: Partial names must be alphanumeric and cannot contain spaces.
compiler.RegisterTemplate("SamplePartial", partialContent);
```

Template views contained in a directory can be automatically registered as follows:

```c#
var compiler = NettleEngine.GetCompiler();

compiler.AutoRegisterViews("../Templates");
```

A template view must use the file extension _.nettle_ and the filename is used as the registered template name, therefore it must be alphanumeric and cannot contain spaces.

The syntax for rendering a partial is:

```
{{> PartialName Model}}
```

The model is optional and if left empty, the current templates model is used instead. The model can be any value assignable to a variable, including a variable reference.