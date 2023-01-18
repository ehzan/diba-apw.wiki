## Code Readability
In computer programming, **readability** refers to the ease with which a human reader can comprehend the purpose, control flow, and operation of source code. It affects the other aspects of [software quality](./Software-Quality), most importantly maintainability.

>**Fact:** programmers spend the majority of their time reading, trying to understand, reusing and modifying existing source code, rather than writing new source code.<sup>[[1]](#Readability_of_source_code)</sup>

Many factors, having little or nothing to do with compiling and executing the code, contribute to readability.

## Coding Conventions
https://en.wikipedia.org/wiki/Coding_conventions

Coding conventions are a set of guidelines that are designed to help improve the **readability** of source code and make software **maintenance** easier.
These conventions usually cover file organization, indentation, comments, declarations, statements, white space, naming conventions, [programming principles](https://en.wikipedia.org/wiki/Category:Programming_principles), architectural best practices, etc.

Code conventions are important to programmers for a number of reasons:

    80% of the lifetime cost of a piece of software goes to maintenance.
    Hardly any software is maintained for its whole life by the original author.
    Code conventions improve the readability of the software, allowing engineers to understand new code more quickly and thoroughly.
    If you ship your source code as a product, you need to make sure it is as well packaged and clean as any other product you create. 

These are guidelines for [software structural quality](https://en.wikipedia.org/wiki/Software_quality_model). [Software programmers](https://en.wikipedia.org/wiki/Programmer) are highly recommended to follow these guidelines to help improve the [readability](https://en.wikipedia.org/wiki/Readability) of their [source code](https://en.wikipedia.org/wiki/Source_code) and make [software maintenance](https://en.wikipedia.org/wiki/Software_maintenance) easier. Coding conventions are only applicable to the human maintainers and [peer reviewers](https://en.wikipedia.org/wiki/Peer_review) of a software project. Conventions may be formalized in a documented set of rules that an entire team or company follows,[[1]](https://en.wikipedia.org/wiki/Coding_conventions#cite_note-1) or may be as informal as the habitual coding practices of an individual. Coding conventions are not enforced by [compilers](https://en.wikipedia.org/wiki/Compiler).

## Naming Conventions<sup>[[2]](#Naming_convention)</sup>
A **naming convention** is a set of rules for choosing the names of identifiers that denote variables, types, classes, objects, functions, etc. Different naming formats may be used for different classes of identifiers.

Some of the most famous formats, are illustrated below:

Formatting | Name(s)
-- | --
threewordsidentifier | flatcase
THREEWORDSIDENTIFIER | UPPERCASE
threeWordsIdentifier | [camelCase](https://en.wikipedia.org/wiki/Camel_case), lowerCamelCase, medialCapitals
ThreeWordsIdentifier | PascalCase, UpperCamelCase
three_words_identifier | [snake_case](https://en.wikipedia.org/wiki/Snake_case), pothole_case
THREE_WORDS_IDENTIFIER | MACRO_CASE, SCREAMING_SNAKE_CASE
Three_Words_Identifier | Pascal_Snake_Case, Title_Case
three-words-identifier | [kebab-case](https://en.wikipedia.org/wiki/Letter_case#Kebab_case), dash-case, lisp-case
tHreEwORdIDentIFIer | [Alternating caps](https://en.wikipedia.org/wiki/Alternating_caps), Studly caps
threeWordsIdentifierString | Type last
strThreeWordsIdentifier | [Hungarian notation](https://en.wikipedia.org/wiki/Hungarian_notation)

![camelCase.png](https://raw.githubusercontent.com/ehzan/diba-apw/main/assets/camelCase.png)

### Microsoft .NET naming convention<sup>[[3]](#.NET)</sup><sup>[[4]](#C#)</sup>
*Microsoft .NET* recommends **PascalCase** for most identifiers expect private field, local variable, and parameter names. **camelCase** is recommended for local variables and parameters. Private fields (which are neither const nor static), are given names using **camelCase preceded by an underscore**; e.g. _totalCount.

A special exception to PascalCase is made for two-letter acronyms that begin an identifier; in these cases, both letters are capitalized (e.g. IOStream). This is not the case for longer acronyms (e.g. XmlStream). The names given to interfaces would be PascalCase preceded by the capital letter I, as in IEnumerable.

Microsoft further recommends that no type prefix hints (Hungarian notation) are used. Instead of using Hungarian notation, it is recommended to end the name with the base class' name; LoginButton instead of btnLogin.

### Python naming convention<sup>[[5]](#Python_and_Ruby)</sup>
Python recommends **PascalCase** for class names, **MACRO_CASE** for constants, and **snake_case** for other names.

If a name is intended to be private, it is prefixed by one or two underscores. Names can also be suffixed with an underscore to prevent conflict with Python keywords. Two or more leading underscores and no more than one trailing underscore is used for class attributes that one does not want subclasses to use. Prefixing and suffixing with double underscores - the so-called *dunder* (double under) methods in Python - are reserved for *magic names* which fulfill special behaviour in Python objects.

### Sun Microsystems naming convention for Java<sup>[[5]](#Java)</sup>
A sample of naming conventions set by *Sun Microsystems* for the Java programming language are listed below:


___
<a id=Readability_of_source_code>1.</a> https://en.wikipedia.org/wiki/Computer_programming#Readability_of_source_code
<br><a id=Naming_convention>2.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)
<br><a id=.NET>3.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)#.NET
<br><a id=C#>4.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)#C#
<br><a id=Python_and_Ruby>5.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)#Python_and_Ruby
<br><a id=Java>6.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)#Java