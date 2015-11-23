# Welcome to Untech.SharePoint wiki!

<p align = center>[[images/linq-sharepoint-logo.png]]</p>

**Please use the sidebar on the right to navigate through this WIKI.**

---

**Untech.SharePoint** is a set of libraries that extends LINQ and gives you a new way to work with lists in SharePoint.

Here are the main project features:
* Supports both CSOM and SSOM
* Annotational mapping (i.e. based on attributes)
* Supports custom mappings
* Built-in base field converters
* Supports custom field converters
* Can work with external lists
* Supports Get, Add, Update, Delete methods on non-external lists

---

Briefly speaking, you can do next things:

* Annotate entities:
```cs
    [SpContentType]
    public class TestListItem : Entity
    {
        [SpField]
        public virtual string SomeField { get;set; }     

        [SpField]
        public virtual string SomeField2 { get;set; }
    }
```

* Define a context:
```cs
 	public class WebDataContext : SpServerContext<WebDataContext>
    {
        public WebDataContext(SPWeb web, Config config) 
            : base(web, config)
        {

        }

        [SpList(Title = "Test List")]
        public ISpList<TestListItem> TestList 
        { 
        	get { return GetList(x => x.TestList); }
    	}
    }
```

* Register all contexts and converters, initialize context:
```cs
	// SSOM:
    var cfg = ServerConfig.Begin()
        .RegisterMappings(n => n.Annotated<WebDataContext>())
        .BuildConfig();

    var web = new SPSite("http://localhost/sites/some").OpenWeb();
    var ctx = new WebDataContext(web, cfg);

    // CSOM:
    var cfg = ClientConfig.Begin()
        .RegisterMappings(n => n.Annotated<WebDataContext>())
        .BuildConfig();

    var clientCtx = new ClientContext("http://spserver/sites/some");
    var ctx = new WebDataContext(clientCtx, cfg);
```

* Use IQueryable
```cs
    var result = ctx.TestList
        .Where(n => n.SomeField.StartsWith("TTT") && n.SomeField2 == "Approved")
        .Where(n => n.Title.Contains("LALA"))
        .ToList();
```

* Use Get, Add, Update, Delete
```cs
    ctx.TestList.Update(item);
```
