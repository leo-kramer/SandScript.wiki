# NPM Packages 📦

## devDependencies
- ESLint
> _ESLint_ is a linter that checks whether your code is not only semantically correct, but also consistent in style.

- Gulp
> _Gulp_ is a task runner, which means it automates repetitive tasks in a web development workflow. It is commonly used for tasks such as compiling CSS from Sass, concatenating and minifying JavaScript files, optimizing images, and live-reloading web pages during development.

- Gulp concat
> _Gulp concat_ is a task in the Gulp build system that concatenates multiple files into a single file.

- Nodemon
> With _Nodemon_ your server will automatically start running as soon as you have updated something. Normally you would have to run `node server.js` every time you change the terminal to reload your page. Using the run script below, _Nodemon_ can automatically do `node server.js` in the terminal on every change.
> ```
> "scripts": {
>      "start": "nodemon server.js"
>    },
> ```
> Then run `npm run start` in the terminal to let the run script work.

## Dependencies
- bcrypt
> _bcrypt_ is an NPM that hashes passwords. This ensures more an extra level of security for the user in case the database of a project gets compromised.

- body-parser
> _body-parser_ is a piece of middleware that extracts information from the HTML of a project via `req.body`.

- camelCase
> _camelCase_ is an NPM package that upholds camelCase standards instead of hyphen or any other alternatives.

- cookie-parser
> Dit is een hulpmiddel dat wordt gebruikt om cookies te lezen en te decoderen die zijn opgeslagen in de HTTP-header van een inkomend verzoek. Het maakt deze informatie toegankelijk voor andere delen van de webapplicatie.

- cookie-session
> Dit is een andere middleware die wordt gebruikt om sessies op te slaan in de vorm van cookies op de client-side. Hiermee kunnen webapplicaties informatie over gebruikerssessies opslaan en ophalen, zoals inloggegevens of voorkeuren, voor een meer gepersonaliseerde ervaring.

- dotenv
> _dotenv_ is a tool to save database log in information. This way you can hide that information when pushing it to GitHub to avoid your database from becoming compromised.

- EJS
> _EJS_ is a templating engine that can be used to print out dynamic data. It also is used for partials.

- Express
> _Express_ is an NPM that you can use to set up routing in your server. In your code, indicate at _Express_ "if the user is on this page, show this". It is also easy to use with templating engines, because you can also load data with the page in this case.

- Express Session
> _Express Session_ is a way to integrate sessions within your project. This way _Express_ saves the information that is recorded that session wishes to be recorded and can be used until the session gets terminated (or the server itself restarts).

- MongoDB
> The _MongoDB_ NPM package allows connection to the database of SandScript.

- Quill
> _Quill_ is a WYSIWYG (What You See Is What You Get) text editor. This allows the user not only to type text in a text field, but also to style it. _Quill_ does this by means of. HTML, this means that this data can also be retrieved to the database and can easily be printed with styling from another part of the website. _Quill_ also has a lot of configuration options.
