The Nettle environment provides information about, and means to manipulate, the current environment. The environment is managed by the static [NettleEnvironment](https://github.com/craigbridges/Nettle/blob/master/src/Nettle/NettleEnvironment.cs) class. There available methods are listed below.

By default, the environment variables collection contains a list of all variable values found in the [System.Environment](https://docs.microsoft.com/en-us/dotnet/api/system.environment) class using the GetEnvironmentVariables method.

### GetEnvironmentVariable
Retrieves the value of a Nettle environment variable. Example:

```c#
var path = NettleEnvironment.GetEnvironmentVariable
(
    "SystemRoot"
);

Debug.WriteLine(path);

// Displays C:\Windows
```

### SetEnvironmentVariable
Sets the value of a Nettle environment variable. Example:

```c#
NettleEnvironment.SetEnvironmentVariable
(
    "NettleNuGetUrl",
    "https://www.nuget.org/packages/Nettle"
);
```

### Environment Functions
There is a GetEnvironmentVariable [function](https://github.com/craigbridges/Nettle/wiki/Functions) that can be used in templates to retrieve environment variables with Nettle.

Example:

```
{{@GetEnvironmentVariable("NettleNuGetUrl")}}
```

Renders:

```
https://www.nuget.org/packages/Nettle
```