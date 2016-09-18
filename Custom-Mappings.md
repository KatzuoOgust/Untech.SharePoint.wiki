#### Contents

1. [Start Point](#start-point)
2. [Namespace Untech.SharePoint.Common.Mappings](#namespace-untechsharepointcommonmappings)
3. [Namespace Untech.SharePoint.Common.MetaModels.Providers](#namespace-untechsharepointcommonmetamodelsproviders)


## Start Point

1. Create own mapping source and inherit it from [MappingSource](#abstract-class-mappingsourcetcontext)
2. Implement [IMetaListProvider](#interfacce-imetalistprovider)
3. Implement [IMetaContentTypeProvider](#interfacce-imetacontenttypeprovider)
4. Implement [IMetaFieldProvider](#interfacce-imetafieldprovider)
5. Configure and register your mapping as usual: `cfgBuilder.RegisterMappings(n => new YourMappingSource());`

**[Back to Top](#contents)**


## Namespace Untech.SharePoint.Common.Mappings


### Abstract class MappingSource&lt;TContext&gt;

Represents class that can create **[MetaContext](Meta-Models#class-metacontext)** and resolve list title for the specified member of this context.
**TContext** - Type of the data context that is associated with this instance of the MappingSource{TContext}

**Property:**

* `Type ContextType` - Gets **Type** of the associated Data Context class.

**Methods:**

* `abstract MetaContext GetMetaContext()` - Returns instance of **[MetaContext](Meta-Models#class-metacontext)**.
* `abstract string GetListUrlFromContextMember(MemberInfo member)` - Gets list title that associated with **member**.


### Interface IListUrlResolver

Represents interface of object that can resolve list URL by context member.

**Methods:**

* `string GetListUrlFromContextMember(MemberInfo member)` - Gets list URL that associated with **member**.

### Interface IMappingSource

Represents interface that can create **[MetaContext](Meta-Models#class-metacontext)** and resolve list title for the specified member of this context.
Inherits IMetaContextProvider, IListUrlResolver

**Property:**

* `Type ContextType` - Gets **Type** of the associated Data Context class.

**[Back to Top](#contents)**

## Namespace Untech.SharePoint.Common.MetaModels.Providers

### Interface IMetaContextProvider

Represents interface of **[MetaContext](Meta-Models#class-metacontext)** provider.

**Methods:**

* `MetaContext GetMetaContext()` - Returns instance of **[MetaContext](Meta-Models#class-metacontext)**.

### Interface IMetaListProvider

Represents interface of **[MetaList](Meta-Models#class-metalist)** provider.

**Methods:**

* `MetaList GetMetaList([NotNull]MetaContext parent)` - Returns instance of **[MetaList](Meta-Models#class-metalist)**.

### Interface IMetaContentTypeProvider

Represents interface of **[MetaContentType](Meta-Models#class-metacontenttype)** provider.

**Methods:**

* `MetaContentType GetMetaContentType([NotNull]MetaList parent)` - Returns instance of **[MetaContentType](Meta-Models#class-metacontenttype)**.

### Interface IMetaFieldProvider

Represents interface of **[MetaField](Meta-Models#class-metafield)** provider.

**Methods:**

* `MetaField GetMetaField([NotNull]MetaContentType parent)` - Returns instance of **[MetaField](Meta-Models#class-metafield)**.

**[Back to Top](#contents)**