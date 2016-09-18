#### Briefly

* Namespace [Untech.SharePoint.Common.Mappings.Annotation](../tree/master/Src/Untech.SharePoint.Common/Mappings/Annotation)
* [Examples & tests](../tree/master/Src/Untech.SharePoint.Common/Mappings/Annotation)

## Attributes

### SpFieldAttribute

Specifies member that should be mapped to existing SP Field.

Option              | Required   | Meaning
--------------------|------------|---------------
Name                | _Optional_ | SP field internal name. Member name is used as an Internal Name by default.
FieldType           | _Optional_ | SP field type as string. If it wasn't specified it will be resolved automatically.
CustomConverterType | _Optional_ | Type of custom field converter that implements IFieldConverter

### SpFieldRemovedAttribute

Specifies SP field that was in SP ContentType earlier but it was removed and `SpField` cannot be removed from member as it's in base class.


### SpContentTypeAttribute

Used for describing SP ContentType and can be applied to any class. This attribute is optional and can be omited.

Option | Required   | Meaning
-------|------------|---------------
Id     | _Optional_ | SP Content Type Id. "0x01" is used by default.
Name   | _Optional_ | SP Content Type name. Is not in use.

### SpListAttribute

Specifies member that should be mapped to SP list. Can configure SP list url.

Option | Required   | Meaning
-------|------------|---------------
Url    | Required   | Site-relative url of the SP list.

**Example:**
```cs
public class TestListItem
{
	[SpField]
	public virtual string Field1 { get; set; }

	[SpField]
	public virtual string Field2 { get; set; }
}
```