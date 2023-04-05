# Refactoring 🧹

In terms of refactoring, we managed to do the following:
- Re-evaluate our code standards and automatically insert those in a `.prettierrc` file.
- Apply units consistently, specifically within our CSS files.
- The routing worked according to our MVC-model, but we edited the routing so that it was more user friendly (e.g. grouped the routes within `account.js` and `editor.js` with their respective names so that the user understands better what section of the website they are accessing. Since the other pages are nestled into the main navigation they do not get grouped).
- Add a new controller file to handle specific functions that do not belong in `server.js`.
- Added comments for extra explanation where need be.
- Edited names for functions or variables to be clearer.
- Optimised functions in `editor.js`.