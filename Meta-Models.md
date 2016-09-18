
## Namespace Untech.SharePoint.Common.MetaModels

### Class MetaContext

Represents MetaData of **ISpContext**.

* `MetaContext([NotNull]IReadOnlyCollection<IMetaListProvider> listProviders)` - Initializes a new instance with providers of **[MetaList](#class-metalist)** associated with the current context.
* `MetaListCollection Lists` - Gets collection of child **[MetaList](#class-metalist)**.
* `string Url` - Gets or sets SP Web Url.

### Class MetaList

Represents MetaData for SP List

* `MetaList([NotNull]MetaContext context, [NotNull]string listUrl, [NotNull]IReadOnlyCollection<IMetaContentTypeProvider> contentTypeProviders)` - Initializes new instance with:
	* `context` - Metadata of parent **ISpContext**;
	* `listUrl` - Current list url, ;
	* `contentTypeProviders` - Providers of **[MetaContentType](#class-metacontenttype)** that associated with current list.

* `string Url` - Gets the site-relative URL at which the list was placed.
* `string Title` - Gets or sets current list title.
* `bool IsExternal` - Gets or sets whether this list is external.
* `MetaContext Context` - Gets parent **[MetaContext](#class-metacontext)**.
* `MetaContentTypeCollection ContentTypes` - Gets collection of child **[MetaContentType](#class-metacontenttype)**.

### Class MetaContentType

Represents MetaData for SP ContentType.

* `MetaContentType([NotNull]MetaList list, [NotNull]Type entityType, [NotNull]IReadOnlyCollection<IMetaFieldProvider> fieldProviders)` - Initializes new instance.
	* `list`- Metadata of parent SP List;
	* `entityType` - Equivalent .NET type;
	* `fieldProviders` - Providers of **[MetaField](#class-metafield)** that associated with current content type.

* `string Id` - Gets or sets ConetnTypeId
* `string Name` - Gets or sets ContentType display name.
* `MetaList List` - Gets parent **[MetaList](#class-metalist)**.
* `MetaFieldCollection Fields` - Gets collection of child **[MetaField](#class-metafield)**.
* `Type EntityType` - Gets **Type** of associated entity.

### Class MetaField

Represents MetaData for SP Field.

* `MetaField([NotNull]MetaContentType contentType, [NotNull]MemberInfo member, [NotNull]string internalName)` - Initializes new instance with:
	* `contentType` - Parent <see cref="MetaContentType"/>.
	* `member` - Field or property <see cref="MemberInfo"/>.
	* `internalName` - InternalName of the associated SP Field.

* `Guid Id` - Gets or sets SP Field Id.
* `string Title` - Gets or sets SP Field DisplayName.
* `string InternalName` - Gets SP Field internal name.
* `string TypeAsString` - Gets or sets SP Field Type.
* `string OutputType` - Gets or sets SP Field Output Type for calculated fields.
* `bool IsCalculated` - Gets or sets whether this SP field is calculated.
* `bool ReadOnly` - Gets or sets whether this SP field is read-only.
* `bool Required` - Gets or sets whether this SP field is required.
* `bool AllowMultipleValues` - Gets or sets whether this SP field is allow multiple values.
* `string LookupList` - Gets or sets List Title if the current field is a Lookup.
* `string LookupField` - Gets or sets List Field InternalName if the current field is a Lookup.
* `IFieldConverter Converter` - Gets or sets converter associated with the current field.
* `Type CustomConverterType` - Gets or sets converter type if custom field conversion is required.
* `MemberInfo Member` - Gets associated **MemberInfo**.
* `string MemberName` - Gets associated member name.
* `Type MemberType` - Gets associated member type.
* `MetaContentType ContentType` - Gets parent **[MetaContentType](#class-metacontenttype)**.