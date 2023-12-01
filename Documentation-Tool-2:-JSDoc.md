## Author
`Sumaita Binte Shorif (SB)`
## JSDoc Documentation
![Logo JSDoc](https://github.com/JU-High-Fives/Product-Management-System/assets/51522304/b9122c84-c1b2-4fcd-84fc-eb7bbb4b07d0)


## Introduction
> _What is JSDoc?_

JSDoc is a documentation generation tool for JavaScript code. It allows developers to add comments to their code in a specific format, enabling the automatic generation of documentation. This documentation can then be used to understand the functionality of the code, its parameters, return values, and more.

>_Basic Syntax:_

JSDoc uses a syntax similar to JavaDoc and other documentation tools. It involves adding special comments to your code using a specific format. Here's a basic example:

![2](https://github.com/JU-High-Fives/Product-Management-System/assets/51522304/8a87f0a7-584a-4cad-9bd5-f1ce3be9ae6b)

>_Tags and Types:_

JSDoc supports a variety of tags to document different aspects of your code. Some common tags include:

<ul>
<li>@param: Documents a function parameter.</li>
<li>@returns: Documents the return value of a function.</li>
<li>@type: Specifies the data type of a variable.</li>
<li>@description: Provides a detailed description of the code.</li>
<li>@example: Includes example code.</li>
<li>@see: Adds references to other resources or related documentation.</li>
</ul>

## Installation

> _How to install JSDOC?_

Install JSDoc globally using this command:

![3](https://github.com/JU-High-Fives/Product-Management-System/assets/51522304/8e00c937-d235-4b07-9944-205debb84d49)

Or use the following command to install it for a single project:

![4](https://github.com/JU-High-Fives/Product-Management-System/assets/51522304/3223096d-9f76-4f1c-a851-a2bae330d6ef)

## Usage

Click: [Video Link](https://www.youtube.com/watch?v=Nqv6UkTROak).

>_Document_

To start documenting code, a comment has to be added starting with /** over each block of code the user wants to document: Modules, methods, classes, functions, etc.
It can be kept simple by just adding a description:

![5](https://github.com/JU-High-Fives/Product-Management-System/assets/51522304/e614f119-68c5-4c24-9d49-cc346f6b725d)

Or you can take full advantage of JSDoc using tags:

![6](https://github.com/JU-High-Fives/Product-Management-System/assets/51522304/1ce367bc-b74d-4279-998e-51fa0f6f80bd)

Remember, the more info you add to your comments, the more detailed your API documentation will be. But also, find the amount of detail that feels right to you. It's better to have all your code documented with only a few tags than to have only a few methods fully documented using all the tags because it was too much and you couldn't keep up.

>_Export_

After adding the comments all that's left to do is generate your documentation website:

>_Export Files or Folders_

Simply call jsdoc and add the path to the file or folder.

![7](https://github.com/JU-High-Fives/Product-Management-System/assets/51522304/217e7b27-8e41-4ff8-a7c9-b2f9d41fac44)

## Advantages and Disadvantages

>_Advantages:_

Self-Documentation:

<ul>
<li>Advantage: JSDoc allows developers to embed documentation directly within the code. This makes the code self-documenting, providing details about functions, parameters, return types, and more.</li>
<li>Why it matters: Self-documenting code improves code readability and helps developers understand the purpose and usage of various elements without referring to external documentation.</li>
</ul>

Automated Documentation Generation:
<ul>
<li>Advantage: JSDoc facilitates the automatic generation of documentation using tools like the JSDoc command-line interface. This ensures that documentation stays up-to-date with the codebase</li>
<li>Why it matters: Automated documentation saves time and reduces the risk of inconsistencies between code and documentation. It also encourages developers to keep documentation current.<?li>
</ul>

IDE Integration:
<ul>
<li>Advantage: Many integrated development environments (IDEs), such as Visual Studio Code, support JSDoc. This integration provides features like autocompletion, inline documentation, and tooltips based on the JSDoc comments.</li>
<li>Why it matters: IDE support enhances the development experience, making it easier for developers to explore and use APIs while writing code.</li>
</ul>

Type Checking and IntelliSense:
<ul>
<li>Advantage: JSDoc includes support for specifying data types using @type tags. This information can be used by tools for static type checking and to improve IntelliSense features in IDEs.
<li>Why it matters: Type annotations help catch potential errors early in the development process and improve the accuracy of autocompletion suggestions.</li>
</ul>


>_Disadvantages:_

Overhead in Code Maintenance:

<ul>
<li>Disadvantage: Writing and maintaining JSDoc comments requires additional effort, especially in large codebases. Developers need to ensure that comments accurately reflect changes to the code.</li>
<li>Consideration: The benefits of self-documenting code need to be weighed against the time and effort spent on maintaining the documentation.</li>
</ul>

Potential for Outdated Documentation:
<ul>
<li>Disadvantage: If developers do not update JSDoc comments alongside code changes, the generated documentation may become outdated, leading to confusion.</li>
<li>Consideration: Establishing a process to review and update documentation during code reviews can help mitigate this risk.</li>
</ul>

Learning Curve for New Developers:
<ul>
<li>Disadvantage: For developers unfamiliar with JSDoc syntax and conventions, there may be a learning curve to effectively use and understand the documentation.</li>
<li>Consideration: Providing documentation or training on JSDoc usage within the development team can help new members get up to speed.</li>
</ul>

Potential for Redundancy:
<ul>
<li>Disadvantage: In some cases, JSDoc comments may duplicate information already present in the code, potentially leading to redundancy.</li>
<li>Consideration: Striking a balance between concise code and comprehensive documentation is important. Developers should avoid unnecessary repetition.</li>
</ul>

In summary, while JSDoc offers several advantages in terms of code documentation and automation, its effective use requires careful consideration of the potential drawbacks. Balancing the benefits and costs ensures that JSDoc enhances the development process rather than introducing unnecessary complexity.
