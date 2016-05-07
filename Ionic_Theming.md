# Theming

Now that we have the app running in emulator and the initial Menu set up, it's not a bad time to think about the general design, or the theme of the app. 

## Choosing the right colors

Google's `Material Design` has a recommended palette of colors that play well with each other, and that they suggest to be used in mobile apps that are following the `Material Design` principles. You can find this color pallet at the following [link](https://www.google.com/design/spec/style/color.html#color-color-palette).

There's also plenty of useful websites that can be freely used and that can help you select the right colors for your app. The one of these websites is called [MaterialPalette](http://www.materialpalette.com/blue/amber), and this is the website that I used. On this website I've chosen `blue` as my primary color, and `amber` as the secondary one, and then the website showed me 8 different colors for different elements of my app.

## Adding colors to Ionic app

Changing the theme of the Ionic2 app is pretty simple. All the colors are placed inside a file **app/theme/app.variables.scss**. All I needed to do was to change the existing color variables with the color values I got from the MaterialPalette website. 



You can learn more about the Ionic app theming in the [official Ionic documentation](http://ionicframework.com/docs/v2/theming/theming-your-app/).
