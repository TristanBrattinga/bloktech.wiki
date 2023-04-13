# Linters & Formatters 

![application management blog - How to write better code with linting, formatting, and analysis tools](https://user-images.githubusercontent.com/96078643/231901229-4462b4f6-2e77-4d57-b8b1-52dba950c288.png)
<sub>Rautiainen, O. (2020, 10 december). How to write better code with linting, formatting, and analysis tools. Eficode.com. https://www.eficode.com/blog/how-to-write-better-code-with-tools</sub>


Linters and formatters are tools used in web development to improve the quality and readability of code.

* A linter is a tool that analyzes code and identifies potential errors, bugs, or violations. Linters can help catch issues like syntax errors, variable naming conventions, and code formatting inconsistencies. By catching these issues early, linters can help improve your quality and reliability of the code.

* A formatter, on the other hand, is a tool that automatically formats code to support a specific style guide or set of rules. This can include things like indentation, spacing, and line length. By enforcing a consistent style throughout the codebase, formatters can make code easier to read and maintain, and reduce the likelihood of errors and bugs.

## Different kinds of linters

* ### [ESLint](https://eslint.org/)
  ESlint is highly configurable, allowing to customize the linting rules to my own specific coding styles and preferences. ESlint also has a large and active community, providing continuous support, updates, and a vast library of plugins and extensions.

  On other very big benefit is, that ESlint provides real-time feedback during coding, making it easier to identify and fix issues before they become problems. Also the integration with VS Code is amazing.
* ### [JSHint](https://jshint.com/)
  Is a popular linting tool that is similar to ESLint. It has a simpler configuration and rule set, but may not be as flexible as ESLint.
* ### [JSLint](https://www.jslint.com/)
  Is a more opinionated linting tool that enforces a specific set of rules and best practices. It can be a good choice for developers who want a more prescriptive approach to code quality.

What formatters did you research and why did you chose a specific linter to install into your project?
How are your linters and formatters being used? Through NPM run script? With an extension in your code editor?
How did you configure the linters and what rules are you using?

## ESLint configuration

### Usage
I use ESLint through the VS Code extension. This makes it a lot easier to use and less time needed to configure. This way it also has automatic features enabled like, real-time feedback while coding. This extension makes ESLint unstoppable!

### Rules
Down below you can the different rules I have specified for ESLint. The first four rules are linked to my code standards which I incorporate in every project of mine.

<img width="295" alt="Schermafbeelding 2023-04-14 010436" src="https://user-images.githubusercontent.com/96078643/231901564-d93e9d5f-11df-414d-bbeb-f5be2a00a389.png">

The last rule is to configure ESLint with Prettier. This way code gets formatted according to Prettier. By putting at the end of the rules it can overwrite potential other rules that Prettier sees different.

## Formatter configuration
![f6f27280-61e5-11e9-8759-33288e842a50](https://user-images.githubusercontent.com/96078643/231894897-9ecc682a-147e-471d-a675-cde2ad6aa555.png)
<sub>Prettier. (z.d.). GitHub - prettier/prettier: Prettier is an opinionated code formatter. GitHub. https://github.com/prettier/prettier</sub>

For the formatter I have not really done a lot of research, because [Prettier](https://prettier.io/) was the obvious choice. ESLint and Prettier have a seamless integration with eachother. I have also set Prettier as an extension for the formatting in VS Code. This way code gets formatted on paste and save.

<img width="453" alt="Schermafbeelding 2023-04-14 012229" src="https://user-images.githubusercontent.com/96078643/231903544-569076ff-ab7a-4c2b-b20b-76802eea7c65.png">






