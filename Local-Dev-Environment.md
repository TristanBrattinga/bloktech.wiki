# Local Dev Environment

## Code editor 🤓 

![opengraph-home](https://user-images.githubusercontent.com/96078643/231899173-f2f4a74c-142d-4f96-912c-e583bc6f6569.png)
<sub>Visual Studio Code - Code Editing. Redefined. (2021, 3 november). https://code.visualstudio.com/</sub>


I use VS Code as my go to code editor. I have only tried Atom before when doing a coding bootcamp, but I thought it was bit confusing at the beginning. I found out about Visual Studio Code and I'm probably never changing. Unless an even better code editor surfaces 😄 . VS Code has so many great features, that it almost obliterates all other code editors. What I thinl are some of the biggest benefits of VS Code are, git integration, the huge extension registry and just all the configuration options it has. Even for people with no coding experience, it's really easy to understand. This makes it my favourite code editor!

### Themes

I have not yet experimented a lot with the themes within VS Code. I did choose `Monokai Dimmed` as my theme, because I wanted something darker with better code distincion. This theme gives me more colors within my code. I don't want a very big contrast in my code editor, but overall I like dark-themed more.

### Fonts 

I have not yet tried different fonts for my code editor. The default is fine for now, but I will probably change to something bigger and spacious.

## Extensions 🆙 

Here you can find all the extensions I have used in this project and probably will keep on using through my coding carreer.

### [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

![f6f27280-61e5-11e9-8759-33288e842a50](https://user-images.githubusercontent.com/96078643/231894897-9ecc682a-147e-471d-a675-cde2ad6aa555.png)
<sub>Prettier. (z.d.). GitHub - prettier/prettier: Prettier is an opinionated code formatter. GitHub. https://github.com/prettier/prettier</sub>


 
With this extension you can format your code automatically and consistently. Some of the things you can do with this extension are formatting code, customizing formatting options, formatting on save and integration with other tools such as ESLint. Prettier can be integrated with ESLint. I have integrated this combination so that it can provide a more complete code formatting and linting solution.

The Prettier extension can help improve the consistency and readability of your code, which makes it easier to work with and maintain over time. It can also save you time and effort by automating the code formatting process. I have done this by auto formatting on save and paste.


***


### [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments)

<img width="395" alt="MFQJN" src="https://user-images.githubusercontent.com/96078643/231895184-b4a52eff-fc9c-406e-8e29-7045d9960731.png">

<sub>Couldn’t use vs code “‘better comments extension’” for Python. (z.d.). Stack Overflow. https://stackoverflow.com/questions/67236971/couldnt-use-vs-code-better-comments-extension-for-python</sub>

This extension is used to style your comments. This creates more organized code and helps you recognize different parts, labels and tasks within your code.

***

### [EJS Language Support](https://marketplace.visualstudio.com/items?itemName=DigitalBrainstem.javascript-ejs-support)

<img width="546" alt="Schermafbeelding 2023-04-14 002234" src="https://user-images.githubusercontent.com/96078643/231896071-c74e0982-31b8-4e59-8b73-da7936be24db.png">

With this extension VS Code recognizes EJS templating. It gives snippets of the possible EJS tags and the syntax has styling. This extension is a must-have when using EJS as your templating engine.

***

### [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
<img src="https://user-images.githubusercontent.com/96078643/231896956-aa5c80fc-603d-4005-ac5d-dded79b72f95.jpg" width="200px">

<sub>ESLint - Visual Studio Marketplace. (z.d.). https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint</sub>

This extension is to integrate ESLint into VS Code. I have kept my configuration pretty simple, but when wanting to configurate more about ESLint, this is a must when linting. With this extension you can not just see the errors, but also fix them easier and get feedback and documentation.

***

### [Comment Headers](https://marketplace.visualstudio.com/items?itemName=akmarnafi.comment-headers)

![howto](https://user-images.githubusercontent.com/96078643/231897663-fa7fba55-4e7b-4d67-81c4-1a1f6c0d55ba.gif)

<sub>Comment headers - Visual Studio Marketplace. (z.d.). https://marketplace.visualstudio.com/items?itemName=akmarnafi.comment-headers</sub>

This extension is really useful when dealing with bigger applications. It keeps everything organized and you can divide blocks of code very easy. It makes your code more readable and when using certain headers for certain part you develop a standard in building out your code. 

I have used it in this manner:

To make the distinction between headers of sections and headers of code, I have used `//header-lg` for large headers and `/header-sm` for smaller headers. For example, I used `//header-lg` to say, this section is for the routes. And I used `/header-sm` to say, this route is for the registration feature..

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

