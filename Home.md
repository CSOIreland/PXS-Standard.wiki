# PXS Standard - DRAFT 0.1

## Introduction

This document is the **DRAFT 0.1** of the **PXS Standard**, including general rules and assumptions for layout.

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
* Entries are identified by an _UPPER CASE_ `KEYWORD`
* `KEYWORD`(s) names are in _UPPER CASE_ characters
* `KEYWORD` definitions end with a _semi-colon_ `;` character 
* `KEYWORD` definitions may flow on multiple lines provided the _semi-colon_ `;` character is the end of the definition
* The physical ordering of `KEYWORD`(s) in the document has no relevance to sorting or any other meaningful concept
* The assignment operator for a `KEYWORD` is the _equal_ `=` character. i.e. `KEYWORD="Hello World";`
* The _back-slash_ `\` character is the escape character for the _double-quote_ `"` character
* The _dot_ `.` character is the decimal separator symbol for numbers in accordance with the majority of coding-languages i.e. _Java_, _JavaScript_, _C#_ etc...
* _Scalar_ value types:
  * `String`: enclosed within _double-quote_ `"` characters. i.e. `"Hello World"` or `"This is an \"escaped\" word"`  
  * `Date`: enclosed within _double-quote_ `"` characters and using the pattern "yyyy-mm-ddThh:mm.ss.sssZ" in accordance with the [Standard ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) i.e. `"2020-08-20T13:54.143"`
  * `Number`: NOT enclosed within any characters. i.e. `1234` or `1234.56` 
  * `Boolean`: NOT enclosed within any characters. i.e. `true` or `false` 
  * `Null`: NOT enclosed within any characters. i.e. `null`
* _Structured_ value types:
  * `Array`: enclosed within _square-bracket_ `[]` characters, with each value represented by any _Scalar_ value type and separated by the _coma_ `,` character. Values in the array are ordered according to their physical position. 
i.e. `[1234.56,null,"Hello World"]`.
* Any *Hypertext REFerence** such as _HTTP(s)_ links use the _absolute_ notation (i.e. https://www.something.com/home/subject) S rather then the _relative_ one (i.e. /home/subject). 
* Zero (0) or more _white-space_ characters (spaces, tabs, line-breaks (see _Regular Expression_ `*\s`) are allowed before and after the following special characters: 
  * _equal_ `=` (Assignment operator)
  * _coma_ `,` (`Array` value separator)
  * _semi-colon_ `;` (End of `KEYWORD` definition)
This is to comply with the majority of coding languages, providing code-flexibility and human-readability. i.e. `KEYWORD = "Hello World";` or `[1234.56, null]` etc...

## KEYWORD Syntax
`KEYWORD`(s) are oriented to a general Object representation, having (optional) properties `{"PROPERTY"}`, (optional) attributes `("ATTRIBUTE")` and (optional) languages `<"LANGUAGE">`. 

* `{"PROPERTY"}`: a property is represented by a type of `String`. It is enclosed within the _round-brackets_ `()` characters, it is optional and attached to a `KEYWORD`. It is used to specify different properties the same `KEYWORD` or simply create an abstract nested level.
* `("ATTRIBUTE")`: a attribute is represented by a type of `String`. It is enclosed within the _round-brackets_ `()` characters, it is optional and attached to any `KEYWORD` or `KEYWORD{"PROPERTY"}`. It is used to define a set of attributes against a `KEYWORD` or `KEYWORD{"PROPERTY"}`. 
* `<"LANGUAGE">`: a language is represented by a type of `String`. It is enclosed within the _less/greater-than_ `<>` characters and it can be attached to any `KEYWORD`, `{"PROPERTY"}`or `("ATTRIBUTE")`. It defines a specific language by using the [2-Digit ISO 639-1 Language Code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) with reference to a value from the **LANGUAGES** `KEYWORD`. i.e. `<"en">` for English or `<"fi">` for Finnish etc...

`KEYWORD`(s) can then be expressed by the following general syntax:

* `KEYWORD`: with  no property, no attribute and language neutral.
* `KEYWORD<"LANGUAGE">`: with no property, no attribute and language specific.
* `KEYWORD("ATTRIBUTE")`: with  no property, an attribute and language neutral.
* `KEYWORD("ATTRIBUTE")<"LANGUAGE">`: with  no property, an attribute and language specific.
* `KEYWORD{"PROPERTY"}`: with a property, no attribute and language neutral.
* `KEYWORD{"PROPERTY"}<"LANGUAGE">`: with a property, no attribute and language specific.
* `KEYWORD{"PROPERTY"}("ATTRIBUTE")`: with a property, an attribute and language neutral.
* `KEYWORD{"PROPERTY"}("ATTRIBUTE")<"LANGUAGE">`: with a property, an attribute and and language specific.

## KEYWORD(s) List
This section provides information about all available `KEYWORD`(s) with their properties, attributes and languages where applicable:

### PXS
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the version of the **PXS Standard** used within the document, in order to validate and parse the document against a specific standard/version.
  * Example: `PXS = "0.1";`

### HREF
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the absolute **Hypertext REFerence** (i.e. _HTTP(s)_ link) to the specific PXS document.
  * Example: `HREF = "https://ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/MSM01/PXS/0.1";`

### MATRIX
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the identification code of the Dataset.
  * Example: `MATRIX = "MSM01";`

### LANGUAGES
  * Mandatory: **Yes**
  * Type: `Array`
  * Description: list of all available languages in the document. The records in the array are of type `String` using the [2-Digit ISO 639-1 Language Code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). At least one language must be provided.
  * Example: `LANGUAGE = ["en", "fi"];`

### TITLE`<"LANGUAGE">`
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the short title for the Dataset, language specific.
  * Example: `TITLE<"en"> = "Consumer Price Index";`

### DESCRIPTION`<"LANGUAGE">`
  * Mandatory: **No**
  * Type: `String`
  * Description: the general description of the Dataset, language specific.
When custom formatting is required, then it is recommended to use the [BBCode](https://en.wikipedia.org/wiki/BBCode) syntax rather than [HTML](https://en.wikipedia.org/wiki/HTML) in order to avoid security issues after parsing and visualizing the document.
  * Example: `DESCRIPTION<"en"> = "Monthly unemployment records released by the [b]Revenue[/b] ...";`

### UPDATED
  * Mandatory: **No**
  * Type: `Date`
  * Description: the date and time the Dataset was last updated.
  * Example: `UPDATED = "2020-08-20T13:54.143";`

### NOTE`<"LANGUAGE">`
  * Mandatory: **No**
  * Type: `String`
  * Description: additional text-based information about the Dataset, language specific. 
When custom formatting is required, then it is recommended to use the [BBCode](https://en.wikipedia.org/wiki/BBCode) syntax rather than [HTML](https://en.wikipedia.org/wiki/HTML) in order to avoid security issues after parsing and visualizing the document.
  * Example: `NOTE<"en"> = "This statistic complies with the [b]EU Directive 123/A[/b] of 2003 ...";`

### COPYRIGHT`("ATTRIBUTE")`
This entry can be broken down by the following attributes:
##### COPYRIGHT("NAME")
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the name of the entity owning the Copyright of the Dataset.
  * Example: `COPYRIGHT("NAME") = "Statistic Finland";`
##### COPYRIGHT("HREF")
  * Mandatory: **No**
  * Type: `String`
  * Description: the **Hypertext REFerence** (i.e. HTTP(s) link) to the Copyright owner.
  * Example: `COPYRIGHT("HREF") = "https://www.stat.fi";`

### INDEXES
  * Mandatory: **Yes**
  * Type: `Array`
  * Description: the list of the Dimensions Codes described in the Dataset. Each value in the array is of type `String`. The physical order of the dimensions in the array is very important as it determines the sorting of the values under the **DATA** `KEYWORD` according to the [Row-Major-Order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) algorithm. All values must have a **ROLE{"ATTRIBUTE"}** `KEYWORD` associated to.
  * Example: `INDEXES= ["S01C03", "TLIST(A1)", "C0233R01", C0233R02"];`

### ROLE`("ATTRIBUTE")`
This entry can be broken down by the following attributes:
##### ROLE("METRIC")
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the Dimensions Code that identifies the statistic/metric in the Dataset. It must be a value from the **INDEXES** `KEYWORD`.
  * Example: `ROLE("METRIC") = "S01C03";`
##### ROLE("TIME")
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the Dimensions Code that identifies the time in the Dataset. It must be a value from the **INDEXES** `KEYWORD`.
  * Example: `ROLE("METRIC") = "TLIST(A1)";`
##### ROLE("CLASSIFICATION")
  * Mandatory: **Yes**
  * Type: `Array`
  * Description: the Dimensions Codes that identify the classifications in the Dataset. They must be values from the **INDEXES** `KEYWORD`.
  * Example: `INDEXES= ["C0233R01", "C0233R02"];`

### DIMENSION`{"PROPERTY"}("ATTRIBUTE")<"LANGUAGE">`
This keyword provides the meta-data information related to every Dimensions in the Dataset.
Each Dimension is identified by setting the `{"PROPERTY"}` to the relative Dimension Code taken from the **INDEXES** `KEYWORD`.
These entries can be broken down by the following attributes:
##### DIMENSION`{"PROPERTY}`("NAME")`<"LANGUAGE">`
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the name of the Dimension associated to the specified `{"INDEX"}`, language specific. The attribute `("NAME")` applies to every Dimension role.
  * Example: `DIMENSION{"TLIST(A1)"}("NAME")<"en"> = "Census Years";`
##### DIMENSION`{"PROPERTY"}`("UNIT")`<"LANGUAGE">`
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the unit of the Dimension associated to the specified `{"INDEX"}`, language specific. The attribute `("UNIT")` applies only to the Dimension having metric/statistic role.
  * Example: `DIMENSION{"S01C03"}("UNIT")<"en"> = "Euro";` having also `ROLE("METRIC") = "S01C03";`
##### DIMENSION`{"PROPERTY"}`("PRECISION")
  * Mandatory: **Yes**
  * Type: `Number`
  * Description: the decimal precision expressed as a positive integer including zero (0) of the Dimension associated to the specified `{"INDEX"}`, language neutral. The attribute `("PRECISION")` applies only to the Dimension having metric/statistic role.
  * Example: `DIMENSION{"S01C03"}("PRECISION") = 2;` having also `ROLE("METRIC") = "S01C03";`
##### DIMENSION`{"PROPERTY"}`("CODES")
  * Mandatory: **Yes**
  * Type: `Array`
  * Description: the list of Variable Codes described in the Dimension associated to the specified `{"INDEX"}`, language neutral. The attribute `("CODES")` applies to every Dimension role. The physical order of the Variable Codes in the array is very important as it determines the sorting of the variables under the **DATA** `KEYWORD` according to the [Row-Major-Order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) algorithm. 
  * Example: `DIMENSION{"C0233R01"}("CODES") = ["ie", "fi"];` 
##### DIMENSION`{"PROPERTY"}`("VALUES")`<"en">`
  * Mandatory: **Yes**
  * Type: `Array`
  * Description: the list of Variable Values described the Dimension associated to the specified `{"INDEX"}`, language specific. The attribute `("VALUES")` applies to every Dimension role. The physical order of the Variable Values must match the same order used in the **DIMENSION{"INDEX"}("CODES")** `KEYWORD`.
  * Example: `DIMENSION{"C0233R01"}("VALUES") = ["Ireland", "Finland"];` 
##### DIMENSION`{"PROPERTY}`("GEO")`
  * Mandatory: **No**
  * Type: `String`
  * Description: the Geographical reference associated to the Dataset, if any. This is the absolute **Hypertext REFerence** (i.e. _HTTP(s)_ link) to the geographical layer. Where possible, it is recommended to link [GeoJSON](https://en.wikipedia.org/wiki/GeoJSON) (or derived extensions, such as [TopoJSON](https://github.com/topojson/topojson)) resources. The attribute `("GEO")` applies only to the Dimension having the classification role. **N.B.** Only one geographical reference can exists per each Dataset, hencee only one **DIMENSION{"PROPERTY}("GEO")** `KEYWORD` can be specified in the Dataset.
  * Example: `DIMENSION{"C0233R02"}("GEO") = "https://map.repo.ie/counties_2020.json";`

### DATA
  * Mandatory: **No**
  * Type: `Array`
  * Description: the list of data values in the Dataset. This `KEYWORD` is omitted when generating a PXS document containing meta-data information only.
Each value in the array can accept any _Scalar_ value type. The physical order of the values in the array is arranged according to the [Row-Major-Order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) algorithm using the **INDEXES** and **DIMENSION{"PROPERTY"}("CODES")** `KEYWORD`(s) as ordering input.
  * Example: `DATA = [1234, 3456.78];`

### STATUS
  * Mandatory: **No**
  * Type: `Array`It contains metadata at the observation level. When it takes an array form of the same size of value, it assigns a status to each data by position.
  * Description: the list of observations against each data value. This `KEYWORD` is optional omitted when generating a PXS document containing meta-data information only. Each value in the array can accept any _Scalar_ value type. The physical order of the values in the array must reflect the same ordring of the **DATA** `KEYWORD`(s).
  * Example: `STATUS= ["Seasonally Adjusted", null];`

### EXTENSION
This entry can be structured by using any property, attribute and language as following:
##### EXTENSION`{"PROPERTY"}`
##### EXTENSION`{"PROPERTY"}<"LANGUAGE">`
##### EXTENSION`{"PROPERTY"}("ATTRIBUTE")`
##### EXTENSION`{"PROPERTY"}("ATTRIBUTE")<"LANGUAGE">`
  * Mandatory: **No**
  * Type: `String`, `Date`, `Number`, `Boolean`, `Null`, `Array`
  * Description: it allows to extend the standard `KEYWORD`(s) with custom entries. The properties and attributes are completely arbitrary. There is no limit to the number and variation of extensions. These are particularly useful to fulfill custom business requirements but they will not be generally available under the PXS Standard.
  * Example: `EXTENSION("OFFICIAL") = true;` or `EXTENSION{"METHODOLOGY"}("NAME") = "Eurostat EC;` or `EXTENSION{"METHODOLOGY"}("HREF") = "https://ec.europa.eu/eurostat/web/energy/methodology";`


