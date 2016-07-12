**Q: UserInfo has an empty Email property.**

A: There are several reasons why this property is empty:

* FieldUserValue in CSOM won't return Email.
* Earlier user field converter for SSOM had next line of code: `Email = userValue.User.Email`. But that line was removed due to high performance degradation: query worked slower in 5-7 times. 

**Q: No items were enumerated in result.**

A: Probably you're trying to query items with content type id that doesn't match to content type of your enity.

In that case you should 
* verify content type mapping and validate content type id there.
* or you can disable filtering by content type in date context as in example below.

```cs:

	public ISpList<Entity> Entities 
	{ 
		get 
		{ 
			return GetList(c => c.Entities, SpListOptions.NoFilteringByContentType); 
		} 
	}
```

