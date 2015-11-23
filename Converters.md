## Converters

Every field converter should inherit `Untech.SharePoint.Common.Converters.IFieldConverter` interface.
This interface exposes next members:

Method      | Meaning
------------|-------------
Initialize  | Initializes field converter with specified instance of SP field metadata.
FromSpValue | Converts SP value to member type.
ToSpValue   | Converts object of member type to SP value.
ToCamlValue | Converts object of member type to CAML string value.


## Built-In Converters

These libraries have built-in field converters for next field types:
* Text, Note, Choice
* Counter
* _MultiChoice_
* DateTime
* Number
* _Integer_
* _Currency_


## Custom Converters

* [Xml](#custom-xml-covnerter)
* [Json](#custom-json-covnerter)
* [Enum](#custom-enum-covnerter)

### Custom Xml Converter

### Custom Json Converter

### Custom Enum Converter

## Writing own converter

