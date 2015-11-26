Steps

1. [Create and annotate entities](#create-and-annotate-entities)
2. [Create data context](#create-data-context)
3. [Build config](#build-config)
4. [Context initialization and usage](#context-initialization-and-usage)
5. [Build LINQ query](#build-linq-query)
6. [Get, Add, Update, Delete item](#get-add-update-delete-item)


## Create and annotate entities

* Create enities
* Your entity can be inherited from `Untech.SharePoint.Common.Models.Entity` class 
  that has few built-in SP fields.
* Add Untech.SharePoint.Common library reference.
* Add namespace usage `using using Untech.SharePoint.Common.Mappings.Annotation;`
* Annotate enities and their members with attributes:

Attribute Name | Applied To        | Meaning
---------------|-------------------|-----------------
SpField        | Property or field | Specifies member that should be mapped to existing SP Field. Can configure SP field internal name, SP field type as string and custom field converter.
SpFieldRemoved | Proeprty or field | Specifies SP field that was in SP ContentType earlier but it is removed currently.
SpContentType  | Class             | Used for describing SP ContentType. Can configure SP content type Id and Name.
SpList         | Proeprty          | Specifies member that should be mapped to SP list. Can configure SP list title.

**SpFieldAttribute** options

Option              | Required   | Meaning
--------------------|------------|---------------
InternalName        | _Optional_ | SP field internal name. Member name is used as an Internal Name by default.
FieldType           | _Optional_ | SP field type as string. If it wasn't specified it will be resolved automatically.
CustomConverterType | _Optional_ | Type of custom field converter that implements IFieldConverter

**SpContentTypeAttribute** options

Option | Required   | Meaning
-------|------------|---------------
Id     | _Optional_ | SP Content Type Id. "0x01" is used by default.
Name   | _Optional_ | SP Content Type name.

**SpListAttribute** options

Option | Required   | Meaning
-------|------------|---------------
Title  | _Optional_ | SP list title. Member name is used as a List Title by default.

Example:
```cs
	public class TestListItem
	{
		[SpField]
		public virtual string Field1 { get; set; }

		[SpField]
		public virtual string Field2 { get; set; }
	}
```

## Create data context

* Create data context
* Inherit it from SpClientContext for CSOM or inherit it from SpServerContext for SSOM.
* Add properties that will return ISpList<T>. T is a content type entity.
* Add getter to list properties: `return GetList(ctx => ThisProperty);`
* Annotate list properties with SpList attribute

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
	}
```

## Build config

* Init config builder.

```cs
	var cfgBuilder = Untech.SharePoint.Client.Config.ClientConfig.Begin() // CSOM
	var cfgBuidler = Untech.SharePoint.Server.Config.ServerConfig.Begin() // SSOM
```

* Register context and their mappings sources:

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