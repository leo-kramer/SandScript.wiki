# NPM Packages 📦
<!-- Explain which npm packages we used and what they do. You can just copy paste the explanations for it from your individual wiki. -->
We installed the following NPM Packages:

- Express
> _Express_ is an NPM that you can use to set up routing in your server. In your code, indicate at _Express_ "if the user is on this page, show this". It is also easy to use with templating engines, because you can also load data with the page in this case.

- MongoDB
> The _MongoDB_ NPM package allows me to connect to my database at _Mongo_.

- Quill
> _Quill_ is a WYSIWYG (What You See Is What You Get) text editor. This allows the user not only to type text in a text field, but also to style it. _Quill_ does this by means of. HTML, this means that this data can also be retrieved to the database and can easily be printed with styling from another part of the website. _Quill_ also has a lot of configuration options.

- ESLint
> _ESLint_ is a linter that checks whether your code is not only semantically correct, but also consistent in style.

- Nodemon
> With _Nodemon_ your server will automatically start running as soon as you have updated something. Normally you would have to run `node server.js` every time you change the terminal to reload your page. Using the run script below, _Nodemon_ can automatically do `node server.js` in the terminal on every change.
> ```
> "scripts": {
>      "start": "nodemon server.js"
>    },
> ```
> Then run `npm run start` in the terminal to let the run script work.