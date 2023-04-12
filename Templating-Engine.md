## What are templating engines? ⚙️   

![template-engine](https://user-images.githubusercontent.com/96078643/231565515-6f9e68e7-4908-4aff-b74a-a4c73ce9684e.png)

<sub>StudySection. (2021). What are Templating Engines? Blog Posts on famous people, innovations and educational topics. https://studysection.com/blog/what-is-templating-engines-some-commonly-used-templating-engines-with-examples/</sub>

Templating engines are tools used in web development to generate dynamic HTML pages based on a template and some data. With template engines is it possible to separate the presentation logic from the application logic. A Templating engine takes a template file that includes placeholders for dynamic content and processes it with a set of data to generate a complete HTML document. By using this you can create reusable templates that can be used to display different content on a web page. This makes it that there is no need to duplicate the HTML markup. Templating engines usually provide features such as conditional statements, loops, and variables. 

## Which templating engines are there? 🅰️ 🆚 🅱️ 

* [EJS](https://ejs.co/) is a templating engine that allows you to embed JavaScript code directly in your HTML templates. This makes it easy to create 
dynamic web pages with complex logic and conditional statements.
* [Handlebars.js](https://handlebarsjs.com/) Handlebars is also a popular templating engine that uses a simple syntax and can be used with a variety of programming languages. Handlebars is a good choice if you want to keep your templates as simple as possible and avoid using complex logic or conditional statements.
* [Mustache.js](https://mustache.github.io/) is another popular templating engine that is similar to Handlebars in many ways. Mustache is known for its simplicity and flexibility, and it can be used with a wide range of programming languages.
* [Pug](https://pugjs.org/api/getting-started.html) (formerly known as Jade) is a templating engine that uses a unique syntax that is designed to be easy to read and write. Pug is a good choice if you want to create templates that are both simple and expressive.

## Which temlating engine did I chose and why? 💁‍♂️ 

![1_-8c5bXmKhpKg8NRnBMu0zQ](https://user-images.githubusercontent.com/96078643/231510778-f9da2c03-9ed9-4420-ae84-6f6a21c9a4b0.gif)
<sub>Antunes, P. (2022, 7 januari). Tuturial Node.js: how to use engine EJS. - Nerd For Tech - Medium. Medium. https://medium.com/nerd-for-tech/tuturial-node-js-how-to-use-engine-ejs-10b9323ab49a</sub>

I chose for the EJS templating engine because most of my teachers were using this engine and also a lot of examples on the internet use it. I researched all of the templating engines above and found out that EJS is my preferred choice. At first when I was taught about the EJS syntax it looked like straight up alien-writing, but then I got to learn more about it and it was actualy very easy to understand. 

One of the main reasons and a benefits of EJS is that I can use JavaScript in the template files, which means that I can easily create dynamic content. EJS supports a range of features, including conditional statements, loops, and includes, which makes it that you can create complex templates that are easy to read and maintain. It can be used with various frameworks and platforms, such as Node.js and Express.

However, one slight disadvantage I found while researching, is that EJS can sometimes be slower. I have nnot yet experienced this but is happens especially when dealing with large datasets. This is because it generates the HTML document on the server side before sending it to the client, which can result in slower load times.
> A solution to this problem could be to use [gzip compression](https://www.npmjs.com/package/compression).

## Features 🔧 

EJS is mostly used with Express, and there is a dedicated package for EJS-Express integration called "ejs-mate." This package gives additional features like layout support and partials that make it easier to create reusable templates.

* Layout Support: With EJS you can define a common layout for your web page using the "layout" feature. This allows you to create a base layout that includes headers, footers, and other common elements, and then include specific content within the layout.

* Partial Support: EJS also supports the use of partials, which are small template files that can be reused across multiple web pages. This can be useful for creating common elements like navigation menus or footers that appear on multiple pages.


## Additional features/plugins 🔌 

Something I found very annoying was that VS Code didn't recognize what EJS was. It didn't give recommendations or feedback when working with EJS. I started to look for a VS Code extension that maybe gave me the ability to have [EJS Language Support](https://marketplace.visualstudio.com/items?itemName=DigitalBrainstem.javascript-ejs-support), and there was!!

This is a must when using EJS in VS Code. It made my life a lot easier and I could understand better what was happening and needed to be done.

## Conclusion 🏆 
Overall, EJS is a powerful and flexible templating engine that allows me to create dynamic HTML pages with ease. Its simplicity and ease of use make it a great choice for starting with my first Node.js project, and its Javascript support makes it my favorite to create templates. That's why I chose EJS as my preferred templating engine.

***

Sources used:

* [Studysection.com](https://studysection.com/blog/what-is-templating-engines-some-commonly-used-templating-engines-with-examples/)
* [Codementor.io](https://www.codementor.io/@kishandevaliya/why-use-ejs-template-engine-with-expressjs-instead-of-handlebars-15tc0hiefq)