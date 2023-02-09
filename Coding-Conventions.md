### Readability of Code
In computer programming, **readability** refers to the ease with which a human reader can comprehend the purpose, control flow, and operation of source code. Code readability is essential because programmers spend the majority of their time reading, trying to understand, reusing, and modifying existing source code, rather than writing original source code.<sup>[[1]](#Readability_of_source_code)</sup> It affects other aspects of [software quality](./Software-Quality), most importantly **maintainability**. Many factors, having little or nothing to do with compiling and executing the code, contribute to readability.

>Programs must be written for people to read, and only incidentally for machines to execute.
<br> —  Harold Abelson

### Coding Conventions <sup>[[2]](#Coding_conventions)</sup>
Coding conventions are a set of guidelines that are designed to help improve **code readability** and make software **maintenance** easier. Common coding conventions usually cover the following areas:
- [Comment](https://en.wikipedia.org/wiki/Comment_(computer_programming)) conventions <!--
There are two kinds of comments: implementation comments and documentation comments (doc comments). The former addresses the "why" question, while the latter one addresses the "how" question. Doc comments can be extracted to HTML files using tools link the JavaDoc tool.
Too many comments are bad smell. One should refactor their code to be self-documenting, instead of using too many comments.
-->
- [Indentation style](https://en.wikipedia.org/wiki/Indent_style) and [whitespace](https://en.wikipedia.org/wiki/Whitespace_character) conventions <!--
Modern IDEs usually provide tools to automatically format code to apply these conventions.
-->
- Line length and line-breaking conventions
- [Decomposition](https://en.wikipedia.org/wiki/Decomposition_(computer_science)) (factoring)
- [Naming conventions](./Naming-Conventions)
- [programming best practices](https://en.wikipedia.org/wiki/Best_Coding_Practices)
- [Programming principles](https://en.wikipedia.org/wiki/Category:Programming_principles)
- [Programming style](https://en.wikipedia.org/wiki/Programming_style) conventions
<!-- 
Programming style conventions and code conventions are sometimes used interchangeably. But programming style refers to specific conventions, which are about using instructions. These are some examples:
- Adopting the right-hand comparison style
- Using for-each loop construction when working with all elements of a range
- Using curly brackets with all control flow constructions, even when it's optional
- Replacing hard-coded values, often called 'magic numbers', with enumerated values (soft coding)
- Using trailing commas where items in a list are placed on separate lines (a vertical list)
-->

Some good samples are [**C# Coding Conventions**](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions), [**PEP (Python Enhancement Proposals)**](https://peps.python.org/pep-0008/), and [**Sun Microsystems' Code Conventions for Java**](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html).

Coding conventions are only applicable to human maintainers and peer reviewers. They are not enforced by compilers. Conventions may be formalized in a documented set of rules that an entire team or company follows, or may be as informal as the habitual coding practices of an individual.


According to *Sun Microsystems*<sup>[[3]](#codeconventions-introduction)</sup> code conventions are important to programmers for a number of reasons:
- 80% of the lifetime cost of a piece of software goes to maintenance.
- Hardly any software is maintained for its whole life by the original author.
- Code conventions improve the readability of the software, allowing engineers to understand new code more quickly and thoroughly.
- If you ship your source code as a product, you need to make sure it is as well packaged and clean as any other product you create. 

> Any fool can write code that a computer can understand. Good programmers write code that humans can understand. 
<br> — Kent Beck

### Code Refactoring <sup>[[4]](#Refactoring)</sup>
Refactoring refers to a software maintenance activity where source code is modified to improve readability or improve its structure without changing its external behavior. Any change in the design, structure, and/or implementation of the software (its [non-functional](https://en.wikipedia.org/wiki/Non-functional_requirement) attributes), while preserving its [functional](https://en.wikipedia.org/wiki/Functional_requirement) attributes can be considered refactoring.

Refactoring is usually motivated by noticing a [code smell](https://en.wikipedia.org/wiki/Code_smell) and is done to bring the source code into conformance with the team's coding conventions. Common refactoring activities are changing identifier names, breaking large methods or functions into smaller ones, and moving methods or whole classes. Failure to perform refactoring can result in accumulating [technical debt](https://en.wikipedia.org/wiki/Technical_debt), on the other hand, refactoring is one of the primary means of repaying technical debt.
___
<a id=Readability_of_source_code>1.</a> https://en.wikipedia.org/wiki/Computer_programming#Readability_of_source_code
<br><a id=Coding_conventions>2.</a> https://en.wikipedia.org/wiki/Coding_conventions
<br><a id=codeconventions-introduction>3.</a> https://www.oracle.com/java/technologies/javase/codeconventions-introduction.html
<br><a id=Refactoring>4.</a> https://en.wikipedia.org/wiki/Refactoring