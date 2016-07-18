## Converters

Each field converter should implement `Untech.SharePoint.Common.Converters.IFieldConverter` interface.
This interface exposes next members:

Method      | Meaning
------------|-------------
void Initialize(MetaField field) | Initializes field converter with specified instance of SP field metadata.
object FromSpValue(object value) | Converts SP value to member type.
object ToSpValue(object value)   | Converts instance of member type to SP value.
string ToCamlValue(object value) | Converts instance of member type to CAML string value.


## Built-In Converters

These libraries have built-in field converters for next field types:
* [Boolean](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Common/Converters/BuiltIn/BooleanFieldConverter.cs)
* [DateTime](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Common/Converters/BuiltIn/DateTimeFieldConverter.cs)
* [Guid](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Common/Converters/BuiltIn/GuidFieldConverter.cs)
* [Integer, Counter](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Common/Converters/BuiltIn/IntegerFieldConverter.cs)
* [Number, Currency](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Common/Converters/BuiltIn/NumberFieldConverter.cs)
* [Text, Note, Choice](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Common/Converters/BuiltIn/TextFieldConverter.cs)
* Calculated. 
  [Client implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Client/Converters/BuiltIn/CalculatedFieldConverter.cs)
  [Server implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Server/Converters/BuiltIn/CalculatedFieldConverter.cs)
* Content Type Id.
  [Client implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Client/Converters/BuiltIn/ContentTypeIdConverter.cs)
  [Server implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Server/Converters/BuiltIn/ContentTypeIdConverter.cs)
* Geolocation.
  [Client implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Client/Converters/BuiltIn/GeolocationFieldConverter.cs)
  [Server implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Server/Converters/BuiltIn/GeolocationFieldConverter.cs)
* Lookup, MultiLookup.
  [Client implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Client/Converters/BuiltIn/LookupFieldConverter.cs)
  [Server implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Server/Converters/BuiltIn/LookupFieldConverter.cs)
* MultiChoice.
  [Client implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Client/Converters/BuiltIn/MultiChoiceFieldConverter.cs)
  [Server implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Server/Converters/BuiltIn/MultiChoiceFieldConverter.cs)
* Url.
  [Client implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Client/Converters/BuiltIn/UrlFieldConverter.cs)
  [Server implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Server/Converters/BuiltIn/UrlFieldConverter.cs)
* User, UserMulti.
  [Client implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Client/Converters/BuiltIn/UserFieldConverter.cs)
  [Server implementation.](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Server/Converters/BuiltIn/UserFieldConverter.cs)


## Custom Converters

* [Xml](#custom-xml-covnerter)
* [Json](#custom-json-covnerter)
* [Enum](#custom-enum-covnerter)
* [Key-Value](#key-value-converter)
* [Numeric Range](#numeric-range-converter)

### Custom Xml Converter

[Source](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Common/Converters/Custom/XmlFieldConverter.cs)

This converter uses XmlSerializer from System.Xml.Serialization namespace.

### Custom Json Converter

[Source](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Common/Converters/Custom/JsonFieldConverter.cs)

This converter uses Newtonsoft.Json.JsonConvert.

### Custom Enum Converter

[Source](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Common/Converters/Custom/EnumFieldConverter.cs)

This converter allows to convert text value into Enum value. Text value should match with enum name and/or with value that was specified in EnumMemberAttribute (attribute from System.ComponentModel namespace).

### Key-Value Converter

[Source](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Common/Converters/Custom/KeyValueFieldConverter.cs)

Converts Dictionary<string, string> from/to string with format: `Key1:Value1;Key2:Value2`.
Where `:` - key-value delimiter; `;` - items delimiter.

### Numeric Range Converter

[Source](https://github.com/Happi-cat/Untech.SharePoint/blob/master/Untech.SharePoint.Common/Converters/Custom/NumericRangeFieldConverter.cs)

Converts Tuple<double, double> from/to string with format: `Value1..Value2`.


## Writing own converter

It's pretty simple:
just implement `Untech.SharePoint.Common.Converters.IFieldConverter` interface.

**NOTE**: Don't throw **FieldConverterException** as library itself will wrap any exception into proper **FieldConverterException**.

### Usage 1.

You can mark yours converter with **SpFieldConverterAttribute** and specify FieldType that can be used for converter selection. Register field converter with ConfigBuilder.

```cs

	[SpFieldConverter("SomeType")]
	public class SomeConverter: IFieldConverter {  }


	public class SomeEntity {
		[SpField(FieldType = "SomeType")]
		public string Field { get; set; }
	}

	public Config BuildConfig()  {
		return ClientConfig.Begin()
			.RegisterConverters(n => n.AddFromAssembly(/* pass assembly info */))
			.Build();
	}
```

**NOTE**: This solution can be used to override built-in converters.

### Usage 2.

No comments, just an example:

```cs
	public class SomeConverter: IFieldConverter {  }

	public class SomeEntity {
		[SpField(CustomConverterType = typeof(SomeConverter))]
		public string Field { get; set; }
	}
```