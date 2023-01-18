### Code Readability
In computer programming, **readability** refers to the ease with which a human reader can comprehend the purpose, control flow, and operation of source code. It affects the other aspects of [software quality](./Software-Quality), most importantly **maintainability**. Many factors, having little or nothing to do with compiling and executing the code, contribute to readability.

>**Fact:** programmers spend the majority of their time reading, trying to understand, reusing and modifying existing source code, rather than writing new source code.<sup>[[1]](#Readability_of_source_code)</sup>

### Coding Conventions <sup>[[2]](#Coding_conventions)</sup>
Coding conventions are a set of guidelines that are designed to help improve the **readability** of source code and make software **maintenance** easier.
These conventions usually cover file organization, indentation, white space, [naming conventions](./Naming-Conventions), declarations, statements, [decomposition](https://en.wikipedia.org/wiki/Decomposition_(computer_science)), comments, [coding best practices](https://en.wikipedia.org/wiki/Coding_best_practices), [programming principles](https://en.wikipedia.org/wiki/Category:Programming_principles), architectural best practices, etc.

Coding conventions are only applicable to the human maintainers and peer reviewers. They are not enforced by compilers. Conventions may be formalized in a documented set of rules that an entire team or company follows, or may be as informal as the habitual coding practices of an individual.

According to *Sun Microsystems*<sup>[[3]](#codeconventions-introduction)</sup> code conventions are important to programmers for a number of reasons:
- 80% of the lifetime cost of a piece of software goes to maintenance.
- Hardly any software is maintained for its whole life by the original author.
- Code conventions improve the readability of the software, allowing engineers to understand new code more quickly and thoroughly.
- If you ship your source code as a product, you need to make sure it is as well packaged and clean as any other product you create. 

### Code Refactoring <sup>[[4]](#Refactoring)</sup>
Refactoring refers to a software maintenance activity where source code is modified to improve readability or improve its structure without changing its external behavior. 
Any change in the design, structure, and/or implementation of the software (its [non-functional](https://en.wikipedia.org/wiki/Non-functional_requirement) attributes), while preserving its [functional](https://en.wikipedia.org/wiki/Functional_requirement) attributes can be considered refactoring.

Common refactoring activities are changing identifier names, breaking large methods or functions into smaller ones -changing the [factoring](https://en.wikipedia.org/wiki/Decomposition_(computer_science))-, and modifying methods or whole classes.


> Any fool can write code that a computer can understand. Good programmers write code that humans can understand. 
<br> — Kent Beck
___
<a id=Readability_of_source_code>1.</a> https://en.wikipedia.org/wiki/Computer_programming#Readability_of_source_code
<br><a id=Coding_conventions>2.</a> https://en.wikipedia.org/wiki/Coding_conventions
<br><a id=codeconventions-introduction>3.</a> https://www.oracle.com/java/technologies/javase/codeconventions-introduction.html
<br><a id=Refactoring>4.</a> https://en.wikipedia.org/wiki/Refactoring