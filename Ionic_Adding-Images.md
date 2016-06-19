# Adding Images

In this section I'll describe how to add new images to Ionic2 project, and how to use them in pages.

## Add an Image to Project

First we need to add an image to the project. For this, and all future images, we'll add a new **img** directory inside our **app** directory. Now we can add our image to this directory.

## Compile the Image

[Source Code](https://github.com/smukov/AvI/blob/de89893064303b0c5e68599ca1b18131c5311448/Ionic/gulpfile.js)
```javascript
//code omitted for brevity

gulp.task('watch', ['clean'], function(done){
  runSequence(
    ['sass', 'html', 'fonts', 'scripts', 'images'],
    function(){
      gulpWatch('app/**/*.scss', function(){ gulp.start('sass'); });
      gulpWatch('app/**/*.html', function(){ gulp.start('html'); });
      buildBrowserify({ watch: true }).on('end', done);
    }
  );
});

//code omitted for brevity

gulp.task('images', function(){
 return gulp.src('app/img/**/*.+(jpg|png|svg)')
    .pipe(gulp.dest('www/build/img'));
});
```

## Reference the Image

## Conclusion

## Commits

* https://github.com/smukov/AvI/commit/66477c0f9a3342f823f70972be56e762b1f7ca52
* https://github.com/smukov/AvI/commit/de89893064303b0c5e68599ca1b18131c5311448
