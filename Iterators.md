_For each_ loops are supported with any property or variable that is of type IEnumerable. The syntax for using a _for each_ loop is:

```
{{each $.RoleAssignments}}
	<p>Role {{$.RoleName}}</p>
{{/each}}
```

Which would generate something like:

```
<p>Role Admin<p>
<p>Role Customer<p>
```

Nested loops are also supported:

```
{{each $.Users}}
	<p>User {{$.UserName}}</p>

	{{each $.RoleAssignments}}
		<p>Role {{$.RoleName}}</p>
	{{/each}}
{{/each}}
```