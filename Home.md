# Welcome to Untech.SharePoint wiki!

[[images/linq-sharepoint-logo.png]]

**Please use the sidebar on the right to navigate through this WIKI.**

**Untech.SharePoint** is a set of libraries that extend LINQ and provide to you a new way for work with SP.

The main feature of those libraries is that they support both server and client-side SharePoint object models.

And these libraries allow you do next things:

* Define your entities:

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
        public ISpList<TestListItem> TestList { get { return GetList(x => x.TestList); }}
    }
```

* Register all things that you need, like data contexts and converters:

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

* And in the end you will be able to do next:    

```cs
    var result = ctx.TestList
        .Where(n => n.SomeField.StartsWith("TTT") && n.SomeField2 == "Approved")
        .Where(n => n.Title.Contains("LALA"))
        .ToList();
```