**Basic steps**

1. [Create and annotate entities](#create-and-annotate-entities)
2. [Create data context](#create-data-context)
3. [Build config](#build-config)
4. [Context initialization and usage](#context-initialization-and-usage)
5. [Build LINQ query](#build-linq-query)
6. [Get, Add, Update, Delete item](#get-add-update-delete-item)


## Create and annotate entities

* Create enities
* Your entity can be inherited from `Untech.SharePoint.Common.Models.Entity` class 
  that already has few built-in SP fields.
* Add **Untech.SharePoint.Common** library reference.
* Add namespace usage: `using Untech.SharePoint.Common.Mappings.Annotation;`.
* Annotate enities and their members with `SpField` attributes. Full list of annotational attributes can be found [here](Annotational-Mapping).


## Create data context

* Create data context class
* Inherit it from `Untech.SharePoint.Client.Data.SpClientContext` for CSOM or inherit it from `Untech.SharePoint.Server.SpServerContext` for SSOM.
* Add properties that will return `Untech.SharePoint.Common.Data.ISpList<T>`. *T* represents class that will be associated with the specified list content type.
* Add getter to list properties: `return GetList(ctx => ThisProperty);`.
* Annotate list properties with SpList attribute.

Example:
```cs
	public class WebDataContext : SpServerContext<WebDataContext>
	{
		public WebDataContext(SPWeb web, Config config) 
			: base(web, config) { }

		[SpList(Title = "Test List")]
		public ISpList<TestListItem> TestList 
		{ 
			get { return GetList(x => x.TestList); }
		}

		[SpList]
		public ISpList<TestListItem> AnotherTestList 
		{ 
			get { return GetList(x => x.AnotherTestList); }
		}
	}
```

## Build config

* Initialize config builder.

```cs
	var cfgBuilder = Untech.SharePoint.Client.Config.ClientConfig.Begin() // CSOM
	var cfgBuidler = Untech.SharePoint.Server.Config.ServerConfig.Begin() // SSOM
```

* Register all data contexts and specify their mappings sources:

```cs
	cfgBuilder.RegisterMappings(n => n.Annotated<WebDataContext>());

```

* Complete configuration: `var cfg = cfgBuilder.Build();`

> NOTE: Configuration instance can be done as a singleton.


## Context initialization and usage

Example: 
```cs
	// CSOM
    var clientCtx = new ClientContext("http://spserver/sites/some");
    var ctx = new WebDataContext(clientCtx, cfg);
	
	// SSOM
	var web = new SPSite("http://localhost/sites/some").OpenWeb();
    var ctx = new WebDataContext(web, cfg);
```

## Build LINQ Query

ISpList<T> inherits from IQueryable<T> so you can query items like in example below:
```cs
	var result = ctx.TestList
        .Where(n => n.SomeField.StartsWith("TTT") && n.SomeField2 == "Approved")
        .Where(n => n.Title.Contains("LALA"))
        .ToList();

```

## Get, Add, Update, Delete item

Usage of these methods will be identical and will have common limitations.
They can be used with non-external SP lists only and entity type should have mapped Id field.

```cs
	ctx.TestList.Update(item);
```