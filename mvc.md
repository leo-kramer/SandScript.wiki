# MVC Model 🏠

<!-- Show the map structure (you can just use screenshots) and explain how the MVC model got applied -->

MVC stands for Model View Controller. It is a design pattern in software development that separates the overall code into different functionalities:

- Model handles the structure of the data
- View handles what is shown on the screen
- Controller handles the logic of the app and acts as a 'bridge' between the Model and View

## Implementation

![Map structure of the project](./img/Map-structure.png 'Map structure of the project')

Above is a picture showing how we implemented the MVC model into our project.

The 'views' map has our ejs files which shows HTML code, which is then shown in the browser if the user goes to one of these pages.

The 'controllers' map has the code of our features in it. The code is divided into different files that represent the different features of the Sandscript app.

We decided not to make a seperate folder for the model but to implement that part of the code into our controller files. This is because it is easier for us to understand our code that way and since we don't use any database schema packages like Mongoose.
