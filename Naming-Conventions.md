A **naming convention** is a set of rules for choosing the names of identifiers that denote variables, types, classes, objects, functions, etc. Naming conventions enable readers to understand the code more quickly. They can also give information about the intent of the identifier -for example, whether it's a constant, method, or class- which can be helpful in understanding the code.

Different **naming formats** may be used for different classes of identifiers.

### Naming Formats <sup>[[1]](#Multiple-word_identifiers)</sup>
Some of the most famous formats, are illustrated below:
Formatting | Name(s)
-- | --
threewordsidentifier | flatcase
THREEWORDSIDENTIFIER | UPPERCASE, ALL CAPS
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

### Microsoft .NET naming convention <sup>[[2]](#.NET)</sup><sup>[[3]](#C#)</sup>
*Microsoft .NET* recommends **PascalCase** for most identifiers expect private field, local variable, and parameter names. **camelCase** is recommended for local variables and parameters. Private fields (which are neither const nor static), are given names using **camelCase preceded by an underscore**; e.g. _totalCount.

A special exception to PascalCase is made for two-letter acronyms that begin an identifier; in these cases, both letters are capitalized (e.g. IOStream). This is not the case for longer acronyms (e.g. XmlStream). The names given to interfaces would be PascalCase preceded by the capital letter I, as in IEnumerable.

Microsoft further recommends that no type prefix hints (Hungarian notation) are used. Instead of using Hungarian notation, it is recommended to end the name with the base class' name; LoginButton instead of btnLogin.

### Python naming convention<sup> [[4]](#Python_and_Ruby)</sup>
Python recommends **PascalCase** for class names, **MACRO_CASE** for constants, and **snake_case** for other names.

If a name is intended to be private, it is prefixed by one or two underscores. Names can also be suffixed with an underscore to prevent conflict with Python keywords. Two or more leading underscores and no more than one trailing underscore is used for class attributes that one does not want subclasses to use. Prefixing and suffixing with double underscores - the so-called *dunder* (double under) methods in Python - are reserved for *magic names* which fulfill special behaviour in Python objects.

### Sun Microsystems naming convention for Java<sup> [[5]](#Java)</sup>
A naming convention set by *Sun Microsystems* for the Java programming language, recommends use of **PascalCase** for class and interface names. Methods should be verbs or (multi-word names that begin with a verb) in **camelCase**. Local variables, instance variables, and class variables are also written in **camelCase**. One-character variable names should be avoided except for temporary throwaway variables. Constants should be written in **MACRO_CASE**.
___
<a id=Multiple-word_identifiers>1.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)#Multiple-word_identifiers
<br><a id=.NET>2.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)#.NET
<br><a id=C#>3.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)#C#
<br><a id=Python_and_Ruby>4.</a> https://en.wikipedia.org/wiki/Naming_convention_(programming)#Python_and_Ruby
<br><a id=Java>5.</a> https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html