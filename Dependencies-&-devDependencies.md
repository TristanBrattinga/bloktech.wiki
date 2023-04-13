## Package manager 📦 🧑‍💼 

<img width="500px" alt="Schermafbeelding 2023-04-13 230822" src="https://user-images.githubusercontent.com/96078643/231883262-0e5d78d9-87b8-4e82-aff3-c9c65911c2fb.png">

<sub>Modulecounts. (z.d.). http://www.modulecounts.com/</sub>

A package manager is a software tool where you can install, update and manage software packages. These are pre-made modules that are ready to use for your own software application. They can be used for operating systems, programming languages, and application frameworks. Package managers can make it a lot easier to manage dependencies for your application.

There are a few package managers compliant with Node.js. Down below you can find a list of these package managers and their benefits:

* [NPM](https://www.npmjs.com/) allows users to search, install, update, and remove Node.js packages from a centralized registry. It also provides features like semantic versioning, dependency resolution, and peer dependencies, which help to manage package compatibility and ensure the smooth functioning of Node.js applications.
* [Yarn](https://yarnpkg.com/) is a popular package manager that was developed by Facebook, and it is designed to be compatible with the npm registry.
* [pnpm](https://pnpm.io/) is compatible with Node.js and is know for its speed and disk space efficiency.

Npm is the default package manager for Node.js applications, so it has the most support, packages and the largest open-source community. I think npm is really easy to use and has a great benefit over the other ones. Especially since you can also get packages from the npm registry with the other package managers. 

`This shows how big npm is. That's why my choice goes out to NPM!!`

![what-is-npm](https://user-images.githubusercontent.com/96078643/231882015-d45a957c-1aab-4268-83e3-a4ce552bb7cb.png)
<sub>Abba, I. (2022). What Is npm? An Introduction to Node’s Package Manager. Kinsta®. https://kinsta.com/knowledgebase/what-is-npm/</sub>

## Dependencies 🅰️ 

Dependencies are external software components that a software application relies on to function properly. They can be other software modules, libraries, frameworks, or even other applications or services. Dependencies need to be installed and configured correctly for the application to work as intended. They are managed through a configuration file called package.json, which lists all the dependencies required by the application. Managing dependencies is an important part of development to make sure the application runs correctly.


## devDependencies 🅱️ 

Devdependencies are software modules that are only required during development and testing of an application. They are not needed for the application to run in a production environment. Devdependencies are managed separately from dependencies and can be installed using the `npm install` command with the `--save-dev` option.

## Global & Local 🌐 🆚 📍 

It is also available to install npm packages global or local. The main difference between global and local installation of npm packages is where the packages are installed and how they are used.

* Global installation installs packages globally on your system, making them available to all Node.js projects and scripts on your machine. To install packages globally, you can use the `npm install -g <package-name>` command.

* Local installation installs packages locally in the project's directory, making them only available to that specific project or application. To install packages locally, you can use the `npm install <package-name>` command.

Global packages are typically used for command-line tools and utilities that are used across different projects, while local packages are used to manage project-specific dependencies.
> A good example of a package that should be globally installed is [nodemon](https://nodemon.io/).


## Used Packages 📦 

I used the `NPM package manager` with Node.js to install and use packages for my application. Down below you can find a list of the installed packages and what they do:

### dependencies
* [bcrypt](https://www.npmjs.com/package/bcrypt): a library to help you hash passwords.
* [camelcase](https://www.npmjs.com/package/camelcase): Correctly handles Unicode strings.
* [chalk](https://www.npmjs.com/package/chalk): Terminal string styling done right.
* [compression](https://www.npmjs.com/package/compression): zips file traffic.
* [connect-mongodb-session](https://www.npmjs.com/package/connect-mongodb-session): MongoDB-backed session storage for Express.
* [dotenv](https://www.npmjs.com/package/dotenv): Dotenv is a zero-dependency module that loads environment variables from a .env file into process.env.
* [ejs](https://www.npmjs.com/package/ejs): templating engine.
* [express](https://www.npmjs.com/package/express): Fast, unopinionated, minimalist web framework for Node.js.
* [express-ejs-layouts](https://www.npmjs.com/package/express-ejs-layouts): Layout support for ejs in express
* [express-session](https://www.npmjs.com/package/express-session): To utilize sessions inside of application.
* [method-override](https://www.npmjs.com/package/method-override): Lets you use HTTP verbs such as PUT or DELETE in places where the client doesn't support it.
* [mongodb](https://www.npmjs.com/package/mongodb): database driver for Node.js.
* [mongoose](https://www.npmjs.com/package/mongoose): is a MongoDB object modeling tool designed to work in an asynchronous environment.
* [multer](https://www.npmjs.com/package/multer): is a node.js middleware for handling multipart/form-data, which is primarily used for uploading files.
* [passport](https://www.npmjs.com/package/passport): is Express-compatible authentication middleware for Node.js.
* [passport-local](https://www.npmjs.com/package/passport-local): lets you authenticate using a username and password in Node.js applications.
* [repeat-string](https://www.npmjs.com/package/repeat-string): Repeat the given string n times. Fastest implementation for repeating a string.
* [slug](https://www.npmjs.com/package/slug): Slugifies strings, even when they contain Unicode.
* [swing](https://www.npmjs.com/package/swing): A swipeable cards interface. The swipe-left/swipe-right for yes/no input.
* [xss](https://www.npmjs.com/package/xss): is a module used to filter input from users to prevent XSS attacks.

### devDependencies
* [nodemon](https://nodemon.io/): will monitor for any changes in your source code and automatically restart your server. Perfect for development.
* [eslint](https://eslint.org/): statically analyzes your code to quickly find problems. It is built into most text editors and you can run ESLint as part of your continuous integration pipeline.
  * [eslint-config-prettier](https://prettier.io/)
  * eslint-config-standard
  * eslint-plugin-import
  * eslint-plugin-n
  * eslint-plugin-promise