# Code Standards
<img src="https://user-images.githubusercontent.com/96078643/231752936-b798605d-a593-4a96-8967-6bc140480e71.jpg" width="700px">

<sub>Gupta, A. (2021). Importance of Coding Standard and Code Quality in Software Development. Multidots. https://www.multidots.com/importance-of-code-quality-and-coding-standard-in-software-development/</sub>

### ES6
I am making use of ES6, which allows me to use arrow functions, simplified object and arrow creation and `let` and `const` variables.

### Code
* camelCase as naming convention
* Arrow functions
* Semicolons at line ends
* Single quotes, with the exception of:
  - Code blocks to clarify the code 
  - Comments to explain the code

#### *Comments
For comment blocks, install the 'Comment headers' extension in VS Code. To make the distinction between headers of sections and headers of code, I used `//header-lg` for large headers and `/header-sm` for smaller headers. For example, `//header-lg` to say, this section is for the routes. And `/header-sm` to say, this route is for the user. This way it is easier to read and understand the code and what happens where.

`//header-lg` example:

```js

/**========================================================================
 *                            Section Header
 *========================================================================**/ 
```

`/header-sm` example:

```js

/**----------------------
 *    Code Header
 *------------------------**/
```

`//` example: 

```js
// Line specific comment
```

### Commit messages

* FIX: for bug fixes
* COM: comments for clarification
* FEAT: new code / feature
* REF: refactoring to improve code
* ADD: create or edit map structure / add files
* DEL: deleted files