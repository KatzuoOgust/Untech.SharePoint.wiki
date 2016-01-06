## Throw not supported exception without items loading

	00:00:00.0004807 - NotSupportedException

## Server

* Any,All operations (No mappings)
```
	00:00:00.0047429 - no predicate, no ordering, row limit = 1
	00:00:00.0059294 - predicate, row limit = 1
```

* Load only one item and map it to .NET object
```
	00:00:00.0063680 - no predicate, row limit = 1
	00:00:00.0085321 - predicate, row limit = 1
```
* Load 10 items and map all fields
```
	00:00:00.0242741 - no predicate, row limit = 10, map all fields
	00:00:00.0280271 - predicate, row limit = 10, map all fields
```
* Load 10 items and *map only one(two) field(s)*
```
	00:00:00.0046779 - no predicate
```
* Load 60 items and map all fields
```
	00:00:00.1319313
```
* Load 60 items and map only one(two) field(s)
```
	00:00:00.0105661
```

## Client

* Any,All operations (No mappings)
```
	00:00:00.0402574 - no predicate, no ordering, row limit = 1
	00:00:00.0475295 - predicate, row limit = 1
```

* Load only one item and map it to .NET object
```
	00:00:00.0401648 - no predicate, row limit = 1
	00:00:00.0437733 - predicate, row limit = 1
```

* Load 10 items and map all fields
```
	00:00:00.0465013 - no predicate, row limit = 10, map all fields
	00:00:00.0480814 - predicate, row limit = 10, map all fields
```
* Load 10 items and *map only one(two) field(s)*
```
	00:00:00.0456318 - no predicate
```
* Load 60 items and map all fields
```
	00:00:00.0725490 - strange, but it's faster than SSOM?!
```
* Load 60 items and map only one(two) field(s)
```
	00:00:00.0496178
```

## Approximate

	00:00:00.001 - map fields
