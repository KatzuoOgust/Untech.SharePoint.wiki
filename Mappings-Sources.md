One of the next ways can be used for data mapping creation:

* [Annotation](Annotation-Mapping)
* [Class-like mapping](Class-Like-Mapping)
* [Custom mappings](Custom-Mappings)

Register mappings when they are done:
```cs
	cfgBuilder
		.RegisterMappings(n => n.Annotated<WebDataContext>())
		.RegisterMappings(n => new DataContextMap())
		.RegisterMappings(n => new YourOwnMapping());

```
