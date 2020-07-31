There is a function `cnm.estimates.make_color_movie()`, but the documentation says that it will be merged with the `play_movie()` method of the `estimates` class. Moreover, the `make_color_movie()` function doesn't seem to work properly.  
The `cnm.estimates.play_movie()` method indeed provides a `use_color=True` flag, which can be used for generating a color movie. By default, it generates a panel of 3 movies next to each other with the color-coded one in the middle. It is possible to generate a movie with the color-coded movie only by converting the corresponding `Y_rec_color` matrix with the color-coded data to a movie with the `cm.movie()` function (see the section 'Handling movies' of the *CaImAn* documentation:
```
cm.movie(Y_rec_color)
```