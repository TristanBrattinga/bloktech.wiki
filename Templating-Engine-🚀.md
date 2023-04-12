## What are templating engines?  

Templating engines are tools used in web development to generate dynamic HTML pages based on a template and some data. They allow developers to separate the presentation logic from the application logic. A Templating engine takes a template file that includes placeholders for dynamic content and processes it with a set of data to generate a complete HTML document. This allows developers to create reusable templates that can be used to display different content on a web page. This makes it that there is no need to duplicate the HTML markup. Templating engines usually provide features such as conditional statements, loops, and variables to allow developers to create dynamic content with ease. 

## Which templating engines are there?

* [EJS](https://ejs.co/) is a templating engine that allows you to embed JavaScript code directly in your HTML templates. This makes it easy to create 
dynamic web pages with complex logic and conditional statements.
* [Handlebars.js](https://handlebarsjs.com/) Handlebars is also a popular templating engine that uses a simple syntax and can be used with a variety of programming languages. Handlebars is a good choice if you want to keep your templates as simple as possible and avoid using complex logic or conditional statements.
* [Mustache.js](https://mustache.github.io/) is another popular templating engine that is similar to Handlebars in many ways. Mustache is known for its simplicity and flexibility, and it can be used with a wide range of programming languages.
* [Pug](https://pugjs.org/api/getting-started.html) (formerly known as Jade) is a templating engine that uses a unique syntax that is designed to be easy to read and write. Pug is a good choice if you want to create templates that are both simple and expressive.

## Which temlating engine did I chose and why?

![1_-8c5bXmKhpKg8NRnBMu0zQ](https://user-images.githubusercontent.com/96078643/231510778-f9da2c03-9ed9-4420-ae84-6f6a21c9a4b0.gif)
<sub>Antunes, P. (2022, 7 januari). Tuturial Node.js: how to use engine EJS. - Nerd For Tech - Medium. Medium. https://medium.com/nerd-for-tech/tuturial-node-js-how-to-use-engine-ejs-10b9323ab49a</sub>

I chose for the EJS templating engine because most of my teachers were using this engine and also a lot of examples on the internet use it. I researched all of the templating engines above and found out that EJS is my preferred choice. At first when I was taught about the EJS syntax it looked like straight up alien-writing, but then I got to learn more about it and it was actualy very easy to understand. 

One of the main reasons and a benefits of EJS is that I can use JavaScript in the template files, which means that I can easily create dynamic content. EJS supports a range of features, including conditional statements, loops, and includes, allowing developers to create complex templates that are easy to read and maintain. It can be used with various frameworks and platforms, such as Node.js and Express.

However, one slight disadvantage to other templating engines can be, is that EJS can sometimes be slower. This is especially when dealing with large datasets. This is because it generates the HTML document on the server side before sending it to the client, which can result in slower load times.
> A solution to this problem could be to use compression (e.g, gzip).

## Features

EJS (Embedded JavaScript) has a range of additional plugins and features that can enhance its functionality and make it easier to use. Here are some of the most popular ones:

Express.js Integration: EJS is commonly used with the Express.js web application framework, and there is a dedicated package for EJS-Express integration called "ejs-mate." This package provides additional features like layout support and partials that make it easier to create reusable and maintainable templates.

Layout Support: EJS allows developers to define a common layout for their web pages using the "layout" feature. This allows developers to create a base layout that includes headers, footers, and other common elements, and then include specific content within the layout.

Partial Support: EJS also supports the use of partials, which are small template files that can be reused across multiple web pages. This can be useful for creating common elements like navigation menus or footer sections that appear on multiple pages.

Custom Tags: EJS allows developers to define custom tags that can be used within the template files. This can be useful for creating shorthand syntax for commonly used elements or for defining custom logic that can be reused across multiple templates.

Client-Side Rendering: EJS can also be used for client-side rendering, which allows web pages to be generated on the client side using JavaScript rather than on the server side. This can improve performance and reduce server load, especially for large datasets.

Asynchronous Rendering: EJS also supports asynchronous rendering, which allows web pages to be generated asynchronously in the background. This can improve performance by allowing other parts of the web page to load while the template is being processed.

Overall, EJS is a powerful templating engine with a range of additional plugins and features that can enhance its functionality and make it easier to use. Whether you're looking to improve performance, create reusable templates, or customize the syntax of your templates, EJS has something to offer.



## Additional features/plugins

Something I found very annoying was that VS Code didn't recognize what EJS was. It didn't give recommendations or feedback when developing with EJS. I started to look for a VS Code extension that maybe gave me the ability to have [EJS Language Support](https://marketplace.visualstudio.com/items?itemName=DigitalBrainstem.javascript-ejs-support), and there was!!



## Conclusion
Overall, EJS is a powerful and flexible templating engine that allows me to create dynamic HTML pages with ease. Its simplicity and ease of use make it a great choice for starting with my first Node.js project, and its Javascript support makes it my favorite to create templates.