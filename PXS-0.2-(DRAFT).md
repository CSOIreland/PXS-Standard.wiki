# PXS (Standard) - Version 0.2 `DRAFT`

## Index
* [Introduction](#Introduction)
* [Main Scope](#Main-Scope)
* [General Syntax](#General-Syntax)
* [KEYWORD Syntax](#KEYWORD-Syntax)
* [KEYWORD List](#KEYWORD-List)
* [Time Syntax (recommendations)](#Time-Syntax-recommendation)
* [Open Topics](#Open-Topics)

## Introduction

This document is the **DRAFT 0.2** of the **PXS (Standard)**, merging the feedback from [Statistics Finland](https://www.stat.fi/index_en.html) and posting queries open to discussion. Please refer to the sample files [0.2.draft.pxs](https://cdn.jsdelivr.net/gh/CSOIreland/PXS-Standard/sample/0.2.draft.pxs) and [0.2.draft.associative.pxs](https://cdn.jsdelivr.net/gh/CSOIreland/PXS-Standard/sample/0.2.draft.associative.pxs) (_highlighting the alternative usage of associative arrays_).

### Comments by
* **`[Stat.fi]`** _Statistics Finland_
* **`[CSO.ie]`** _CSO Ireland_


## Main Scope

The main scope of this version is to provide the following features used to measure any observation regarding changes:
1. Evolve the current [PX Format](https://github.com/CSOIreland/PXS-Standard/files/5095402/px-file_format_specification_2013.pdf) to a **Standard**
2. Use a `text/plain` file type as digital support
3. Describe fully and unambiguously the statistical data & meta-data across multiple languages within a single **Dataset**
4. Describe the Dataset to a _human user_ in a reasonably user-friendly way
5. Describe the Dataset to a _machine_ in a standard and easy-to-parse way, like using _Regular Expressions_ 
6. Enable the unambiguous exchange of the Dataset across different systems
7. Enable the unambiguous dissemination of the Dataset to the general public
8. Allow flexibility to fit different business requirements
9. Possibility to convert from PX (Format) to PXS (Standard)

**N.B.** The PXS (Standard) breaks any backward compatibility with existing PX (Format).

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
  * `String`: enclosed within _double-quote_ `"` characters. i.e. `"Hello World"` or `"This is an \"escaped\" word"`. When custom formatting is required, it is recommended using the [BBCode](https://en.wikipedia.org/wiki/BBCode) syntax rather than [HTML](https://en.wikipedia.org/wiki/HTML) in order to avoid security issues after parsing, embedding and visualizing the document over the Web. Any logic on how to visualize the content can be delegated to the application layer (i.e. displaying a HREF as a clickable link)
  * `Date`: enclosed within _double-quote_ `"` characters and using the pattern `yyyy-mm-ddThh:mm.ss.sssZ` in accordance with the [Standard ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) i.e. `"2020-08-20T13:54.143"`
  * `Number`: NOT enclosed within any characters. i.e. `1234` or `1234.56` 
  * `Boolean`: NOT enclosed within any characters. i.e. `true` or `false` 
  * `Null`: NOT enclosed within any characters. i.e. `null`
* _Structured_ value types:
  * `Array`: enclosed within _square-bracket_ `[]` characters, with each value represented by any _Scalar_ value type and separated by the _coma_ `,` character. Values in the array are ordered according to their physical position. 
i.e. `[1234.56,null,null,"Hello World"]`.
  * `Associative Array`: enclosed within _square-bracket_ `[]` characters, with each record is a key-pair `index`:`value` separated by the _coma_ `,` character and . The operator that relates the `index` to the `value` is the _colon_ `:` character. The `index` is positive integer number starting from 0 (zero) and representing the absolute physical position of the record in the array. The `value` is represented by any _Scalar_ value type. `null` values can be omitted for better compression.
i.e. `[0:1234.56,3:"Hello World"]`.
* Any HREF (Hypertext REFerence) such as _HTTP(s)_ links use the _absolute_ notation (i.e. https://www.something.com/home/subject) rather then the _relative_ one (i.e. /home/subject). 
* Zero (0) or more _white-space_ characters like _spaces_, _tabs_, _line-breaks_ (see _Regular Expression_ `*\s`) are allowed before and after the following special characters.  This is to comply with the majority of coding languages, providing code-flexibility and human-readability. i.e. `KEYWORD = "Hello World";` or `[ 1234.56, null ]` etc...
  * _equal_ `=` 
  * _coma_ `,` 
  * _colon_ `:` 
  * _semi-colon_ `;` 
  * _curly-brackets_ `{}` 
  * _square-brackets_ `[]` 
  * _round-brackets_ `()`
  * _less/greater-than_ `<>`

* **`[Stat.fi]`**: Include the _colon_ `:` character and suggest associative relationship.
* **`[CSO.ie]`**: Agreed. Associative Arrays proposed for structured types.

## KEYWORD Syntax
`KEYWORD`(s) are oriented to a general Object representation, having an (optional) identity `("IDENTITY")`, (optional) property `{"PROPERTY"}` and (optional) language `["LANGUAGE"]`. 

* `("IDENTITY")`: an identity is represented by a type of `String` enclosed within the _ROUNDY-brackets_ `()` characters. It is optional and attached to a `KEYWORD`. It is used to identify different variations of the same `KEYWORD` or simply create an abstract nested level.
* `{"PROPERTY"}`: a property is represented by a type of `String` enclosed within the _CURLY-brackets_ `{}` characters. It is optional and attached to any `KEYWORD` or `KEYWORD("IDENTITY")`. It is used to define a set of properties against a `KEYWORD` or `("IDENTITY")`. 
* `["LANGUAGE"]` a language is represented by a type of `String` enclosed within the square brackets `[]`characters. It can be attached to any `KEYWORD`, `("IDENTITY")`or `{"PROPERTY"}`. It defines a specific language by using the [2-Digit ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes), [3-Digit ISO 639-2](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes), [IETF BCP-47](https://en.wikipedia.org/wiki/IETF_language_tag) language codes with reference to a value from the **LANGUAGES** `KEYWORD`. Please refer to the keyword [LANGUAGES](#LANGUAGES) for more details. i.e. `["en"]` for English or `["fi"]` for Finnish etc...
* Every unique possible combinations of `KEYWORD`, `("IDENTITY")`, `{"PROPERTY"}`, `["LANGUAGE"]` can be expressed only once in the entire document. Duplicate combinations (overriding) are not allowed because `KEYWORD`s are unsorted in the document.

`KEYWORD`(s) can then be expressed by the following general syntax:
  * `KEYWORD`: with  no identity, no property and language neutral.
  * `KEYWORD["LANGUAGE"]`: with no identity, no property and language specific.
  * `KEYWORD{"PROPERTY"}`: with  no identity, a property and language neutral.
  * `KEYWORD{"PROPERTY"}["LANGUAGE"]`: with  no identity, a property and language specific.
  * `KEYWORD("IDENTITY")`: with a identity, no property and language neutral.
  * `KEYWORD("IDENTITY")[LANGUAGE"]`: with an identity, no property and language specific.
  * `KEYWORD("IDENTITY"){"PROPERTY"}`: with an identity, a property and language neutral.
  * `KEYWORD(IDENTITY"){"PROPERTY"}["LANGUAGE"]`: with an identity, a property and and language specific.

## KEYWORD List
This section provides information about all available `KEYWORD`(s) with their identities , properties and languages where applicable:

### PXS
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the version of the **PXS (Standard)** used within the document, in order to validate and parse the document against a specific standard/version.
  * Example: `PXS = "0.2";`

### LINK
  * Mandatory: **No**
  * Type: `String`
  * Description: the absolute **Hypertext Reference** (i.e. _HTTP(s)_ link) to the specific PXS document.
  * Example: `LINK= "https://ws.cso.ie/public/api.restful/PxStat.Data.Cube_API.ReadDataset/MSM01/PXS/0.1";`

### MATRIX
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the identification code of the Dataset.
  * Example: `MATRIX = "MSM01";`

### LANGUAGES
  * Mandatory: **Yes**
  * Type: `Array`
  * Description: list of all available languages in the document. At least one language must be provided. 
  * Recommendations: Consider using the [2-Digit ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes), [3-Digit ISO 639-2](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes), [IETF BCP-47](https://en.wikipedia.org/wiki/IETF_language_tag) language codes as best practice.
  * Example: `LANGUAGES = ["en", "fi"];`
  * Example: `LANGUAGES = ["en-UK", "fi-FI"];`
  * Example: `LANGUAGES = ["en-Latn-UK", "fi-Latn-FI"];`
  * **`[Stat.Fi]`**: recommendation for language codes extended to include **IETF BCP-47** (aka Windows Locales) to support local variants such as `bs-Cyrl-BA`

### TITLE`["LANGUAGE"]`
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the short title for the Dataset, language specific.
  * Example: `TITLE["en"] = "Consumer Price Index";`

### DESCRIPTION`["LANGUAGE"]`
  * Mandatory: **No**
  * Type: `String`
  * Description: the general description of the Dataset, language specific.
  * Example: `DESCRIPTION["en"] = "Monthly unemployment records released by the [b]Revenue[/b] ...";`
  * **`[Stat.fi]`**: refer to BBCode as a recommendation. 

### UPDATED
  * Mandatory: **No**
  * Type: `Date`
  * Description: the date and time the Dataset was last updated.
  * Example: `UPDATED = "2020-08-20T13:54.143";`

### NOTE`["LANGUAGE"]`
  * Mandatory: **No**
  * Type: `String`
  * Description: additional text-based information about the Dataset, language specific.
  * Example: `NOTE["en"] = "This statistic complies with the [b]EU Directive 123/A[/b] of 2003 ...";`

### COPYRIGHT`{"PROPERTY"}`
This entry provides information about Copyright and is broken down by the following properties:
##### COPYRIGHT("CODE")
  * Mandatory: **No**
  * Type: `String`
  * Description: the code or acronym of the entity owning the Copyright of the Dataset.
  * Example: `COPYRIGHT("CODE") = "CSO";`
##### COPYRIGHT("NAME")
  * Mandatory: **No**
  * Type: `String`
  * Description: the name of the entity owning the Copyright of the Dataset.
  * Example: `COPYRIGHT("NAME") = "Central Statistics Office";`
##### COPYRIGHT("LINK")
  * Mandatory: **No**
  * Type: `String`
  * Description: the **Hypertext Reference** (i.e. HTTP(s) link) to the entity owning the Copyright.
  * Example: `COPYRIGHT("LINK") = "https://www.stat.fi";`

### INDEXES
  * Mandatory: **Yes**
  * Type: `Array`
  * Description: the list of the Dimensions Codes described in the Dataset. Each value in the array is of type `String`. The physical order of the dimensions in the array is very important as it determines the sorting of the values under the **DATA** `KEYWORD` according to the [Row-Major-Order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) algorithm. All values must have a **ROLE{"PROPERTY"}** `KEYWORD` associated to.
  * Example: `INDEXES= ["S01C03", "TIME(A)", "C0233R01", "C0233R02", "C0233R03"];`

### ROLE{"PROPERTY"}`
This entry define the Role for each Dimension in the Dataset and is broken down by the following properties:
##### ROLE("METRIC")
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the Dimension Code that identifies the statistic/metric in the Dataset. It must be a value from the **INDEXES** `KEYWORD`.
  * Example: `ROLE("METRIC") = "S01C03";`
##### ROLE("TIME")
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the Dimension Code that identifies the time in the Dataset. It must be a value from the **INDEXES** `KEYWORD`. Please see the [Time Syntax (recommendations)](#Time-Syntax-recommendation) section for more information.
  * Example: `ROLE("TIME") = "TIME(A)";`
##### ROLE("CLASSIFICATION")
  * Mandatory: **Yes**
  * Type: `Array`
  * Description: the Dimensions Codes that identify the classifications in the Dataset. They must be values from the **INDEXES** `KEYWORD`.
  * Example: `ROLE{"CLASSIFICATION"} = ["C0233R01", "C0233R02", "C0233R03"];`
##### ROLE("GEO")
  * Mandatory: **No**
  * Type: `String`
  * Description: the Dimension Code among the Classifications that has a Geo (geographical) role to plot the Dataset on a map in combination with the **GEO** `KEYWORD`. It must be a value from the **INDEXES** `KEYWORD`. **N.B.** The Dataset can have multiple geographical Classifications but only one can be marked with the **ROLE("GEO")** `KEYWORD` for plotting the Dataset over a map.
  * Example: `ROLE("GEO") = "C0233R03";`

### GEOLINK
  * Mandatory: **No**
  * Type: `String`
  * Description: the Geo (geographical) reference of the Classification specified in the **ROLE("GEO")** `KEYWORD` in the Dataset. This is the absolute **Hypertext Reference** (i.e. _HTTP(s)_ link) to the geographical layer in order to plot the Dataset over a map. It is recommended to use a [GeoJSON](https://en.wikipedia.org/wiki/GeoJSON) reference for standardisation. 
  * Example: `GEOLINK= "https://map.repo.ie/counties_2020.json";`

### OFFICIAL
  * Mandatory: **No**
  * Type: `Boolean`
  * Description: the binary indicator marking the Dataset as Official/Unofficial statistics. The definition of Official is not set and it is recommend to describe the context in the **NOTE** `KEYWORD`.
  * Example: `OFFICIAL = true;`

### DIMENSION`'("IDENTITY"){"PROPERTY"}["LANGUAGE"]`
This keyword provides the meta-data information related to every Dimensions in the Dataset.
Each Dimension is identified by setting the `("IDENTITY")` to the relative Dimension Code taken from the **INDEXES** `KEYWORD`.
These entries can be broken down by the following properties:
##### DIMENSION`("IDENTITY")`{"NAME"}`["LANGUAGE"]`
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the name of the Dimension associated to the specified `("IDENTITY")`, language specific. The property `{"NAME"}` applies to every Dimension role.
  * Example: `DIMENSION("TIME(A)"){"NAME"}["en"] = "Census Years";`
##### DIMENSION`("IDENTITY")`{"UNITS"}`["LANGUAGE"]`
  * Mandatory: **Yes**
  * Type: `String`
  * Description: the units of the Dimension associated to the specified `("IDENTITY")`, language specific. The property `("UNITS")` applies only to the Dimension having the **ROLE("METR[IC")** `KEYWORD`.
  * Example: `DIMENSION("S01C03"){"UNITS"}["en"] = "Euro";` having also `ROLE("METRIC") = "S01C03";`
##### DIMENSION`("IDENTITY")`{"COMMENT"}`["LANGUAGE"]`
  * Mandatory: **No**
  * Type: `String`
  * Description: additional text-based information about the Dimension, language specific.
  * Example: `DIMENSION("S01C03"){"COMMENT"} = "List of currencies";`
##### DIMENSION`("IDENTITY")`{"PRECISION"}
  * Mandatory: **Yes**
  * Type: `Number`
  * Description: the decimal precision expressed as a positive integer including zero (0) of the Dimension associated to the specified `{"IDENTITY"}`, language neutral. The property `("PRECISION")` applies only to the Dimension having the **ROLE("METRIC")** `KEYWORD`.
  * Example: `DIMENSION{"S01C03"}("PRECISION") = 2;` having also `ROLE("METRIC") = "S01C03";`
##### DIMENSION`("IDENTITY")`{"CODES"}
  * Mandatory: **Yes**
  * Type: `Array`
  * Description: the list of Variable Codes described in the Dimension associated to the specified `{"IDENTITY"}`, language neutral. The property `("CODES")` applies to every Dimension role. The physical order of the Variable Codes in the array is very important as it determines the sorting of the variables under the **DATA** `KEYWORD` according to the [Row-Major-Order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) algorithm. 
  * Example: `DIMENSION("C0233R01"){"CODES"} = ["ie", "fi", "total"];` 
##### DIMENSION`("IDENTITY")`{"VALUES"}`["en"]`
  * Mandatory: **Yes**
  * Type: `Array`
  * Description: the list of Variable Values described the Dimension associated to the specified `("IDENTITY")`, language specific. The property `("VALUES")` applies to every Dimension role. The physical order of the Variable Values must match the same order used in the **DIMENSION`("IDENTITY")`{"CODES"}** `KEYWORD`.
  * Example: `DIMENSION("C0233R01"){"VALUES"}["en"]= ["Ireland", "Finland", "Total"];` 
##### DIMENSION`("IDENTITY")`{"OBSERVATIONS"}`["LANGUAGE"]`
  * Mandatory: **No**
  * Type: `Array`
  * Description: list of meta-observations about the Dimension's Variables, language specific. Each value in the array can accept any _Scalar_ value type. The physical order of the values in the array must implement the same ordering of the **DIMENSION`("IDENTITY")`{"CODES"}**.
  * Example: `DIMENSION("S01C03"){"OBSERVATIONS"}= [null, "Republic of Finland since 1944"];`
  * Example: `DIMENSION("S01C03"){"OBSERVATIONS"} = [1:"Republic of Finland since 1944"];`
##### DIMENSION`("IDENTITY")`{"ELIMINATION"}
  * Mandatory: **No**
  * Type: `String`
  * Description: the item among the DIMENSION`("IDENTITY")`{"CODES} intended for elimination. Elimination can lead to several use-cases:
    * Identify the item intended for aggregation purpose
    * Identify the item that does not belong to the relative classification 
    * Identify the item that must be suppressed for post-processing.
  * Example: `DIMENSION("C0233R01"){"ELIMINATION"} = "total"`;
  
### DATA
  * Mandatory: **No**
  * Type: `Array`
  * Description: the list of data values in the Dataset. This `KEYWORD` is omitted when generating a PXS document containing meta-data information only.
Each value in the array can accept any _Scalar_ value type. The physical order of the values in the array is arranged according to the [Row-Major-Order](https://en.wikipedia.org/wiki/Row-_and_column-major_order) algorithm using the **INDEXES** and **DIMENSION`("IDENTITY")`{"CODES"}** `KEYWORD`(s) as ordering input.
  * Recommendations: the recommended and probably the best place to position the `DATA` is at the end of the document, as the very last `KEYWORD`. To improve the human readability of the `DATA` (i.e. eyeball search) it is recommended to divide the `DATA` in multiple rows, following a 2-dimensional representation (i.e. CSV-like style)
  * Example: `DATA = [1234, null, null, 3456.78, true, "Pending"];`
  * **`[Stat.fi]`**: `DATA` divided into multiple rows for eyeball search as a recommendation
  * **`[Stat.fi]`**: `DATA` arranged according to the Ravel or Row-Major-Order.
  * **`[CSO.ie]`**: Agreed to the Row-Major-Order.
  * **`[Stat.fi]`**: `DATA` always at the end of the file
  * **`[CSO.ie]`**: While we understand how having the `DATA` at the end of the file could improve the readability, we do not believe that the positioning of any `KEYWORD` should be relevant and neither enforceable. We are suggesting this feedback as a recommendation instead.

  * **`[Stat.fi]`**: `DATA` as a space separated list of values
  * **`[CSO.ie]`**: Values must be always stick to the `Scalar Types` or `Structured Types` proposed in the standard. There cannot be 2 conflicting ways for defining an `Array` of values.

### STATUS`["LANGUAGE"]`
  * Mandatory: **No**
  * Type: `Array`
  * Description: the list of meta-information against each data value, language specific. Each value in the array can accept any _Scalar_ value type. The physical order of the values in the array must implement the same ordering of the **DATA** `KEYWORD`(s). 
  * Example: `STATUS= [null, true, null, "Seasonally Adjusted"];`
  * Example: `STATUS= [1:true, 3:"Seasonally Adjusted"];`

### EXTENSION
This entry can be structured by using any identity, property, language as following:
##### EXTENSION`("IDENTITY")`
##### EXTENSION`("IDENTITY")["LANGUAGE"]`
##### EXTENSION`("IDENTITY"){"PROPERTY"}`
##### EXTENSION`("IDENTITY"){"PROPERTY"}[LANGUAGE"]`
  * Mandatory: **No**
  * Type: `String`, `Date`, `Number`, `Boolean`, `Null`, `Array`
  * Description: it allows to extend the standard `KEYWORD`(s) with custom entries. The identities and properties are completely arbitrary. There is no limit to the number and variation of extensions. These are particularly useful to fulfil custom business requirements but they will not be generally available under the **PXS (Standard)**.
  * Examples: 
    - `EXTENSION("OFFICIAL") = true;` 
    - `EXTENSION("METHODOLOGY"){"NAME"} = "Eurostat EC;` 
    - `EXTENSION("METHODOLOGY"){"LINK"} = "https://ec.europa.eu/eurostat/web/energy/methodology";`

## Time Syntax (recommendation)

The standard targets specifically _Statistical Datasets_, implying the existence of a Time Dimension (see **ROLE("TIME")** above), also generically known as a Period: _"A reference period is the time period for which statistical results are collected or calculated and to which the data refer"_ by [Eurostat](https://ec.europa.eu/eurostat/statistics-explained/index.php/Glossary:Reference_period)

The Standard cannot enforce a strict syntax for any value in the Dataset. The following are only good-sense or best-practice recommendations about how to choose a sensible syntax for a Time Dimension, which are also currently part of the **PX Format**.

The value of the **ROLE("TIME")**, also referred in the INDEXES KEYWORD, can provide implicit information about the **Frequency** of the Dataset when adopting the following (recommended) syntax:
  * `"TIME(A)"` for Annual 
  * `"TIME(T)"` for Triannual
  * `"TIME(H)"` for Half Year
  * `"TIME(Q)"` for Quarterly 
  * `"TIME(M)"` for Monthly
  * `"TIME(W)"` for Weekly
  * `"TIME(D)"` for Daily 
  * `"TIME(S)"` for Scattered

Based on the chosen Frequency, then the codes listed in the **DIMENSION{"IDENTITY"}("CODES")** `KEYWORD` (where `{"IDENTITY"}` refers to the Time Dimension) can adopt the following (recommended) _Regular Expression_ pattern in order to provide a common and logical way to facilitate the parse and read of time points:
  * `-?\d+` for Annual where `ROLE("TIME") = "TIME(A)";` i.e. `1980` for the year 1980
  * `-?\d+T[1,2,3]` for Triannual where `ROLE("TIME") = "TIME(T)";`  i.e. `1980T3` for the third release of the year 1980
  * `-?\d+H[1,2]` for Half Year where `ROLE("TIME") = "TIME(H)";`  i.e. `1980H2` for the second half of the year 1980
  * `-?\d+Q[1,4]` for Quarterly where `ROLE("TIME") = "TIME(Q)";`  i.e. `1980Q3` for the third quarter of the year 1980
  * `-?\d+M(0[1-9]|1[0-2]` for Monthly where `ROLE("TIME") = "TIME(M)";` i.e. `1980M01` for the first month (January) of the year 1980
  * `-?\d+W([0-4][0-9]|5[0-3])`for Weekly where `ROLE("TIME") = "TIME(W)";`  i.e. `1980W04` for the fourth week of the year 1980
  * `-?\d+M(0[1-9]|1[0-2]D([0-2][0-9]|3[0-1])`for Daily where `ROLE("TIME") = "TIME(D)";` i.e. `1980M01D09` for the 9th day of the first month (January) of the year 1980
  * Scattered time points can be a mix of any above, where `ROLE("TIME") = "TIME(S)";`

  * **`[Stat.fi]`**: Move from old relic syntax `TLIST(X1)` to `TIME(X)`. Include Triannual time `TIME(T)` and scattered time `TIME(S)`. 
  * **`[CSO.ie]`**: Agreed. 

## Open Topics

1. **`[Stat.fi]`**: maximum length of inputs/values. **`[CSO.ie]`**: happy to discuss
2. **`[Stat.fi]`**: Title Vs Auto Generated Title. **`[CSO.ie]`**: We believe the Auto Generate Title is irrelevant, because can be self-derived. Also, it cannot be auto-generated in a multi-language table, because there are missing grammar rules on how to concatenate the text-based information.
3. **`[Stat.fi]`**: create an **ACCURACY** property to mark the number of decimal places to show and round accordingly. **`[CSO.ie]`**: Understood… currently we do not have such distinction, but we see the need, perhaps as an optional property. We cannot think of a way to standardize the type of rounding as they do not follow a standard convention… like the “Banker’s rounding” used in our National Accounts. Ideas? We are open to discussion.

