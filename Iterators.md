_For each_ loops are supported with any property or variable that is of type IEnumerable. The syntax for using a _for each_ loop is:

```
{{each $.RoleAssignments}}
	Role: {{$.RoleName}}
{{/each}}
```

Which would generate something like:

```
Role: Admin
Role: Customer
```

Nested loops are also supported:

```
{{each $.Users}}
	User: {{$.UserName}}

	{{each $.RoleAssignments}}
		Role: {{$.RoleName}}
	{{/each}}
{{/each}}
```

The body of an each loop can contain any Nettle code or content. Every time an each statement is rendered, the body is given a new model based on the item in the loop.

All unconflicting properties or variables from the parent model are inherited by the new model (unless the DisableModelInheritance flag is set, see [template flags documentation](https://github.com/craigbridges/Nettle/wiki/Template-Flags) for more information).