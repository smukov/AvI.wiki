# Settings Screen and Application Preferences in Ionic2

http://stackoverflow.com/questions/37640077/ionic-2-cordova-and-typescript-app-preferences-plugin

Had to install `ionic plugin add cordova-sqlite-storage`

http://ionicframework.com/docs/v2/api/platform/storage/SqlStorage/
http://ionicframework.com/docs/v2/native/sqlite/

Added one service into another.

i can't call an static method or variable from an template

Mention the alternative of using the JSON string and one Key - http://www.joshmorony.com/build-a-todo-app-from-scratch-with-ionic-2-video-tutorial/

## Conclusion

Compared to Native Android implementation this was a pure nightmare.

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/ionic-settings.png|alt=Ionic Settings Screen]]

## Commits

* [settingsPage foundation](https://github.com/smukov/AvI/commit/3cea38ba79096bbac1eef8c044a1265c79d880a2)
* [created two services (storage and preferences) and made one inject into another](https://github.com/smukov/AvI/commit/9c93d3b1431f500ff5d454e3f00fa97d9975506c)
* [implemented PreferencesService and Settings Screen](https://github.com/smukov/AvI/commit/fcc7d4eb8ef763074e455a10ab1228374c804558)
* [cordova-sqlite-storage finally started working on emulator](https://github.com/smukov/AvI/commit/11bba804b02da37ea8b82372e2975f414c5d2f73)