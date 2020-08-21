# PXS Standard - DRAFT

## Introduction

This document is a **DRAFT** of the **PXS Standard**, including general rules and assumptions for layout.

The main scope of the PXS Standard is to provide the following features:
* Evolve the current [PX Format](https://github.com/CSOIreland/PXS-Standard/files/5095402/px-file_format_specification_2013.pdf) to a **Standard**
* Utilize a `text/plain` file type as digital support
* Describe fully and unambiguously the statistical data & meta-data across multiple languages within a single **Dataset**
* Describe the Dataset to a _human user_ in a reasonably user-friendly way
* Describe the Dataset to a _machine_ in a standardized and easy-to-parse way, like using _Regular Expressions_ 
* Enable the unambiguous exchange of the Dataset across different systems
* Enable the unambiguous dissemination of the Dataset to the general public

**N.B.** The PXS Standard breaks any backward compatibility with existing PX Format.

## General Syntax 

This section illustrates the general set of rules defining the structured statements and expressions:
* All characters are `CaSe SeNsItIvE` to provide full compatibility across any OS (Operating Systems) and coding-languages
* Entries are identified by an `UPPER CASE` KEYWORD
* KEYWORD definitions end with a _semi-colon_ `;` character 
* KEYWORD definitions may flow on multiple lines provided the _semi-colon_ `;` character is the end of the definition
* The assignment operator for a KEYWORD is the _equal_ `=` character. Zero or more _white-space_ characters (spaces, tabs, line-breaks. See Regular Expression `*\s`) are also allowed before and after the _equal_ `=` character: this is to adhere to the majority of coding languages, providing code flexibility and human readability. i.e. `KEYWORD = "Hello World";` or `KEYWORD="Hello World";` etc...
* The _back-slash_ `\` character is the escape character for the _double-quote_ `"` character
* The _dot_ `.` character is the decimal separator symbol for numbers in accordance with the majority of coding-languages i.e. _Java_, _JavaScript_, _C#_ etc...
* The following syntax applies to _scalar types_:
  * `String`: enclosed within _double-quote_ `"` characters. i.e. `"Hello World"` or `"This is an \"escaped\" word"`  
  * `Number`: NOT enclosed within any characters. i.e. `1234` or `1234.56` 
  * `Boolean`: NOT enclosed within any characters. i.e. `true` or `false` 
  * `Null`: NOT enclosed within any characters. i.e. `null`
* The following syntax applies to _structured types_:
  * `Array`: enclosed within _square-bracket_ `[]` characters, with each value represented by any _scalar type_ and separated by the _coma_ `,` character. Zero or more _white-space_ characters (spaces, tabs, line-breaks. See Regular Expression `*\s`) are also allowed before and after the _coma_ `,` character: this is to adhere to the majority of coding languages, providing code flexibility and human readability. Values in the array are ordered according to their physical position. i.e. `[1234.56, null , "Hello World"]`.
  * `Object`: enclosed within _curly-bracket_ `{}` characters and with each property separated by the _coma_ `,` character. Zero or more _white-space_ characters (spaces, tabs, line-breaks. See Regular Expression `*\s`) are also allowed before and after the _coma_ `,` character: this is to adhere to the majority of coding languages, providing code flexibility and human readability. Object properties are defined by using the _Key-Value Pair_ representation, where the Key is of type `String`, the Value can be any `scalar-type` and the separator is the _column_ `:` character. i.e. `{"id": 1234.56, "test" : null , "something":true}`
* The following syntax applies to a _data type_:
  * `Data`: a list of values where each record is represented by any _scalar type_ and separated by one or more _white-space_ characters (spaces, tabs, line-breaks. See Regular Expression `*\s`). i.e. `"Hello World" 1234 1234.56 null true   "This is an \"escaped\" word"`

* The ordering of KEYWORD(s) in the document has no relevance to sorting or any other meaningful concept

## KEYWORD Syntax
KEYWORD(s) follow the general notion of an _Object_, having (optional) properties `("PROPERTY")` with (optional) attributes `("ATTRIBUTE")` and (optional) languages `("LANGUAGE")`. 

* `("PROPERTY")`: a property is named by a scalar type of `String`. It is enclosed within the _round-brackets_ `()` characters and it is attached to a KEYWORD. It is used to specify variations of the same KEYWORD under a nested level.
* `("ATTRIBUTE")`: a attribute is named by a scalar type of `String`. It is enclosed within the _round-brackets_ `()` characters and it is attached to a PROPERTY. It is used to define a set of characteristic under the same property. 
* `<"LANGUAGE">`: a attribute is named by a scalar type of `String`. It is enclosed within the _less/greater-than_ `<>` characters and it can be attached to any KEYWORD, PROPERTY or ATTRIBUTE. It defines a specific language by using the [2-digit ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language code. i.e. `<"en">` for English or `<"fi">` for Finnish etc...

KEYWORD(s) can then be expressed by the following structures:

* `KEYWORD`: with  no property, no attribute and language neutral.
* `KEYWORD<"LANGUAGE">`: with no property, no attribute and a specified language.
* `KEYWORD("PROPERTY")`: with a property, no attribute and language neutral.
* `KEYWORD("PROPERTY")<"LANGUAGE">`: with a property, no attribute and a specified language.
* `KEYWORD("PROPERTY")("ATTRIBUTE")`: with a property, an attribute and language neutral.
* `KEYWORD("PROPERTY")("ATTRIBUTE")<"LANGUAGE">`: with a property, an attribute and a specified language.

#### KEYWORD<"LANGUAGE">
This section illustrates all the possible options to express a KEYWORD:
* KEYWO

* All objects use a `CODE` as a key. The same codes are used across the different 
•	language versions.

????If an array of items is created, ordering is per the array order.
??? An object entry may be assigned to more than once, provided the assignment refers to different object properties each time.
??? An assignment may be repeated with different language flags where necessary.
??? Order of entities is described by indexes rather than by the order in which they are listed
??? Heading and Stub values are not used, however the builder is free to arrange the DATA field in rows and columns in any combination of rows and columns provided data order is maintained.

•	There are no implicit dimensions. All dimensions, including the statistical dimension, must be declared and assigned.

