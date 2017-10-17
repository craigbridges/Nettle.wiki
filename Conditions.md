_If_ statements are supported with any property or variable that is either of type bool or can be resolved as true or false. The syntax for using an _if_ statement is:

```
{{if $.Active}}
	<p>Currently Active</p>
{{/if}}
```

Nested _if_ statements are also supported:

```
{{if $.Active}}
	<p>Currently Active</p>
	
	{{if $.HasProfile}}
		<p>The user has a profile</p>
	{{/if}}
{{/if}}
```