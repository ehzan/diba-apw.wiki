In computer programming, **code readability** refers to the ease with which a human reader can comprehend the purpose, control flow, and operation of source code. It affects the other aspects of [software quality](./Software-Quality), most importantly maintainability.

>**Fact:** programmers spend the majority of their time reading, trying to understand, reusing and modifying existing source code, rather than writing new source code.<sup>[[1]](#Readability_of_source_code)</sup>

Many factors, having little or nothing to do with compiling and executing the code, contribute to readability. Some of these factors include:
- Following a consistent programming style
- Indent styles (whitespace)
- Comments and self-documented codes
- Decomposition
- Naming conventions

### Naming Conventions<sup>[[2]](#Naming_convention)</sup>
A **naming convention** is a set of rules for choosing the names of identifiers that denote variables, types, classes, objects, functions, etc. Different naming formats may be used for different classes of identifiers.

Some of the most famous formats, are illustrated below:

Formatting | Name(s)
-- | --
threewordsidentifier | flatcase
THREEWORDSIDENTIFIER | UPPERCASE
threeWordsIdentifier | [camelCase](https://en.wikipedia.org/wiki/Camel_case), lowerCamelCase, medialCapitals
ThreeWordsIdentifier | PascalCase, UpperCamelCase
three_words_identifier | [snake_case](https://en.wikipedia.org/wiki/Snake_case), pothole_case
THREE_WORDS_IDENTIFIER | [SCREAMING_SNAKE_CASE](https://en.wikipedia.org/wiki/SCREAMING_SNAKE_CASE), CONSTANT_CASE
Three_Words_Identifier | Pascal_Snake_Case, Title_Case
three-words-identifier | [kebab-case](https://en.wikipedia.org/wiki/Letter_case#Kebab_case), dash-case, lisp-case
tHreEwORdIDentIFIer | [Alternating caps](https://en.wikipedia.org/wiki/Alternating_caps), Studly caps
threeWordsIdentifierString | Type last
strThreeWordsIdentifier | [Hungarian notation](https://en.wikipedia.org/wiki/Hungarian_notation)

![camelCase.png](https://raw.githubusercontent.com/ehzan/diba-apw/main/assets/camelCase.png)

### Microsoft .NET naming convention<sup>[[3]](##.NET)</sup><sup>[[4]](#C#)</sup>
Microsoft .NET recommends **PascalCase** for most identifiers expect private field, local variable, and parameter names. **camelCase** is recommended for local variables and parameters. Private fields (which are neither const nor static), are given names using **camelCase preceded by an underscore**; e.g. _totalCount.

A special exception to PascalCase is made for two-letter acronyms that begin an identifier; in these cases, both letters are capitalized (e.g. IOStream). This is not the case for longer acronyms (e.g. XmlStream). The names given to interfaces would be PascalCase preceded by the capital letter I, as in IEnumerable.

Microsoft further recommends that no type prefix hints (Hungarian notation) are used. Instead of using Hungarian notation, it is recommended to end the name with the base class' name; LoginButton instead of btnLogin.

#### Sun Microsystems naming convention for Java
A sample of naming conventions set by *Sun Microsystems* for the Java programming language are listed below:<sup>[[3]](#Java)</sup>


___
<a id=Readability_of_source_code>1.</a> https://en.wikipedia.org/wiki/Computer_programming#Readability_of_source_code
<br><a id=Naming_convention>2.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)
<br>><a id=.NET>3.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)#.NET
<br>><a id=C#>4.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)#C#
<br><a id=Java>4.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)#Java