### Code Readability
In computer programming, **readability** refers to the ease with which a human reader can comprehend the purpose, control flow, and operation of source code. It affects the other aspects of [software quality](./Software-Quality), most importantly **maintainability**. Many factors, having little or nothing to do with compiling and executing the code, contribute to readability.

>**Fact:** programmers spend the majority of their time reading, trying to understand, reusing and modifying existing source code, rather than writing new source code.<sup>[[1]](#Readability_of_source_code)</sup>

### Coding Conventions <sup>[[2]](#Coding_conventions)</sup>
Coding conventions are a set of guidelines that are designed to help improve the **readability** of source code and make software **maintenance** easier.
These conventions usually cover file organization, indentation, white space, comments, [naming conventions](./Naming-Conventions), declarations, statements, [coding best practices](https://en.wikipedia.org/wiki/Coding_best_practices), [programming principles](https://en.wikipedia.org/wiki/Category:Programming_principles), architectural best practices, etc.

Coding conventions are only applicable to the human maintainers and peer reviewers. They are not enforced by compilers. Conventions may be formalized in a documented set of rules that an entire team or company follows, or may be as informal as the habitual coding practices of an individual.

According to *Sun Microsystems*<sup>[[3]](#codeconventions-introduction)</sup> code conventions are important to programmers for a number of reasons:
- 80% of the lifetime cost of a piece of software goes to maintenance.
- Hardly any software is maintained for its whole life by the original author.
- Code conventions improve the readability of the software, allowing engineers to understand new code more quickly and thoroughly.
- If you ship your source code as a product, you need to make sure it is as well packaged and clean as any other product you create. 

### Refactoring <sup>[[4]](#Refactoring)</sup>
Refactoring refers to a software maintenance activity where [source code](https://en.wikipedia.org/wiki/Source_code) is modified to improve readability or improve its structure. Software is often refactored to bring it into conformance with a team's stated coding standards after its initial release. Any change that does not alter the behavior of the software can be considered refactoring. Common refactoring activities are changing variable names, renaming methods, moving methods or whole classes and [breaking large methods](https://en.wikipedia.org/wiki/Extract_Method) (or [functions](https://en.wikipedia.org/wiki/Function_(programming))) into smaller ones.

In [computer programming](https://en.wikipedia.org/wiki/Computer_programming) and [software design](https://en.wikipedia.org/wiki/Software_design), code refactoring is the process of restructuring existing [computer code](https://en.wikipedia.org/wiki/Computer_code)—changing the [factoring](https://en.wikipedia.org/wiki/Decomposition_(computer_science))—without changing its external behavior. Refactoring is intended to improve the design, structure, and/or implementation of the [software](https://en.wikipedia.org/wiki/Software) (its [non-functional](https://en.wikipedia.org/wiki/Non-functional_requirement) attributes), while preserving its [functionality](https://en.wikipedia.org/wiki/Functional_requirement). Potential advantages of refactoring may include improved code [readability](https://en.wikipedia.org/wiki/Readability) and reduced [complexity](https://en.wikipedia.org/wiki/Cyclomatic_complexity); these can improve the [source code](https://en.wikipedia.org/wiki/Source_code)'s [maintainability](https://en.wikipedia.org/wiki/Maintainability) and create a simpler, cleaner, or more expressive internal [architecture](https://en.wikipedia.org/wiki/Software_architecture) or [object model](https://en.wikipedia.org/wiki/Object_model) to improve [extensibility](https://en.wikipedia.org/wiki/Extensibility). Another potential goal for refactoring is improved performance; software engineers face an ongoing challenge to write programs that perform faster or use less memory.

> Any fool can write code that a computer can understand. Good programmers write code that humans can understand. 
<br> — Kent Beck
___
<a id=Readability_of_source_code>1.</a> https://en.wikipedia.org/wiki/Computer_programming#Readability_of_source_code
<br><a id=Coding_conventions>2.</a> https://en.wikipedia.org/wiki/Coding_conventions
<br><a id=codeconventions-introduction>3.</a> https://www.oracle.com/java/technologies/javase/codeconventions-introduction.html
<br><a id=Refactoring>4.</a> https://en.wikipedia.org/wiki/Refactoring