One of the next ways can be used for data mapping creation:
1. [Annotation](Annotation-Mapping)
2. [Class-like mapping](Class-Like-Mapping)
3. [Custom mappings](Custom-Mappings)

Register mappings when they are done:
```cs
	cfgBuilder
		.RegisterMappings(n => n.Annotated<WebDataContext>())
		.RegisterMappings(n => new DataContextMap())
		.RegisterMappings(n => new YourOwnMapping());

```
