## What is it

**Untech.SharePoint** is a set of libraries that gives you a new way to work with lists in SharePoint.
If you are familiar with such libraries like EF or LINQ-to-SQL you will find this library quite similar to them.

## Pros & cons

Here are the main pros & cons:

	[+] Supports both CSOM and SSOM
	[+] Annotational mapping (i.e. based on attributes)
	[+] Supports custom mappings
	[+] Built-in base field converters
	[+] Supports custom field converters
	[+] Can work with external lists
	[+] Supports Get, Add, Update, Delete methods on non-external lists
	[+] Supports tranlsation of most Queryable methods to CAML query

	[-] Doesn't support tranlsation Queryable.Join to CAML-join (i.e. it would be executed on this side)
	[-] Cannot track changes


## Comparison with analogues

#### SPMetal

	[+] Supports join operation
	[+] Can track changes
	[+] Better support of lookups and relations.

	[-] Fields liek Created, CreatedBy, Modified, ModifiedBy are not created by SPMetal
	[-] Doesn’t support external lists
	[-] Doesn’t support CSOM

