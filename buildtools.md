# Build Tools 🔨
## Gulp
To organise your work environment, it is nice to hav ediffent files for different purposes. Gulp is a tool used in web development to automate repetitive tasks, like compiling CSS or optimizing images. You define the tasks you want it to do in a JavaScript file, and Gulp does them for you when you run it from the command line. It's fast and efficient, and you can add extra features using plugins.

In the code below we show you how we have set-up our gulp file:
```
const gulp = require('gulp')
const concat = require('gulp-concat')

// adds all CSS files in SASS folder in one .CSS file
gulp.task('sass', function() {
  return gulp.src('static/sass/**/*.css')
    .pipe(concat('all.css'))
    .pipe(gulp.dest('static/css'))
})

// Watch task to monitor changes in the SASS files
gulp.task('watch', function() {
  gulp.watch('static/sass/**/*.css', gulp.series('sass'))
})
```

## Gulp concat
Having multiple files for different tasks is a nice way to work within a project. However, loading many separate files can increase page load times and slow down the user experience. Concatenation is the process of merging multiple files into a single file, which reduces the number of requests made to the server and speeds up page load times. So at the same time we made our project a little faster