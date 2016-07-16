# Settings Screen and Application Preferences in Ionic2

After I [implemented](https://github.com/smukov/AvI/wiki/Android-Settings-Screen) the Settings Screen and the required background logic in Android Native in a matter of minutes, I decided to do the same with Ionic2, and it took me 100 times longer to do it. Let's see why.

## Laying out the foundation

As always, I needed to add the required foundation for my new Settings Page by adding a few files and gluing them together in the app. The process was repeated at least 5 times before so I won't go through it again. You can see what I did in my [commit](https://github.com/smukov/AvI/commit/3cea38ba79096bbac1eef8c044a1265c79d880a2).

## Choosing my Approach

The first headache I had was choosing the approach to take when it comes to storing and displaying user preferences in the Ionic2 app. When I did the same thing in Native Android, it was pretty straightforward, documentation suggested the best way to do this and I managed to implement it in 5 minutes by just following the official Android documentation. I was hoping for a similar treatment in Ionic2, however, I didn't get it.

I first went to Ionic2 official documentation to see if I could find a component or some kind of guidance for this, but there was nothing. The useful things I could find is a different storage options I could use and, at the moment of writing, the documentation for them was not very detailed. Basically, there are two options:

* [LocalStorage](http://ionicframework.com/docs/v2/api/platform/storage/LocalStorage/) - a quick and easy storage engine that uses the browser's local storage system for storing key/value pairs. However, this storage is recommended to be used with temporary data only that the app can afford to lose. Given disk space constraints on a mobile device, local storage might be "cleaned up" by the operating system (iOS).
* [SqlStorage](http://ionicframework.com/docs/v2/api/platform/storage/SqlStorage/) - SqlStorage uses SQLite or WebSQL to store data in a persistent SQL store on the filesystem. This is the preferred storage engine, as data will be stored in appropriate app storage, unlike Local Storage which is treated differently by the OS. For convenience, the engine supports key/value storage for simple get/set and blob storage. The full SQL engine is exposed underneath through the `query` method.

It doesn't take a lot of thought to choose between these two options - user preferences need to be persisted and not lost at random, so we'll go with SqlStorage engine.

So that's the storage part. However, I've read somewhere that each mobile platform has their own way of presenting and storing the user preferences. I knew that they have a specific way for storing them, but I didn't notice anything too specific about the presentation part. In my opinion all Android applications are presenting preferences in a similar, but not exactly the same way. Every app has it customized to meet the rest of the layout. And in regard to iOS and Windows Phone, well, I never owned any of the two and have, thus, had very little contact with those platforms, so I cannot really comment. Nevermind, I decided to search the web for a way to present the App Preferences in a platform specific way in Ionic 2. 

I found some 3rd party libraries that some people used with Ionic 1. I thought about using them, but for some reason my gut feeling told me not to go that way. Not sure why, but they just didn't gave me enough confidence, or reason, to use them. So in the end, after quite some time of searching and reading I decided to implement everything manually, and not to worry too much about platform specific presentation right now.

## Installing the `cordova-sqlite-storage` plugin

Using the `SqlStorage` engine requires the [`cordova-sqlite-storage`](https://github.com/litehelpers/Cordova-sqlite-storage) plugin to be installed in our project. Otherwise, the `SqlStorage` will use the WebSQL instead of SQLite, and WebSQL is recommended to be used only during development stage. Because of this I decided to install the `cordova-sqlite-storage` plugin immediately, and a way to do this is by simply executing the following line in the console:

```
ionic plugin add cordova-sqlite-storage
```

This command should download the required files to your project and update some existing files that should wire it all up with the rest of your project. Sounds great, at least in theory. 

### A MAJOR pitfall

I had lost approximately 4 hours of my life trying to figure out why my `SqlStorage` doesn't work when I run the application in an Android emulator. Everything was running great in a browser, however, in an emulator the application just wouldn't start using the database. 

Without going into details with what I did to try and make it work (it includes swearing at the code among other things), here's a single [commit](https://github.com/smukov/AvI/commit/11bba804b02da37ea8b82372e2975f414c5d2f73) that made the SqlStorage work in Android emulator. The is in this line in **Ionic/plugins/android.json** file:

[Source Code](https://github.com/smukov/AvI/blob/11bba804b02da37ea8b82372e2975f414c5d2f73/Ionic/plugins/android.json)
```javascript
{
  "xml": "<feature name=\"SQLitePlugin\"><param name=\"android-package\" value=\"io.sqlc.SQLitePlugin\" /></feature>",
  "count": 1
}
```

I have no idea why this line didn't get added when I run the `plugin add` command. I ended up deducting somehow from the remaining code in the same file that a line above was missing. The moment I added it manually, I deployed a new version of the app to the emulator and everything finally started working. 

## Creating the Data Providers (Services)

Back to the implementation. I decided to create two data providers at this point. One I'll call `StorageService` and it'll be the only service through which my app will communicate with a database. The second one will be `PreferencesService` and it will be used to manipulate the user preference settings specifically. 

First I'll create the `StorageService`.

[Source Code](https://github.com/smukov/AvI/blob/9c93d3b1431f500ff5d454e3f00fa97d9975506c/Ionic/app/services/storage.service.js)
```javascript
import {Storage, SqlStorage} from 'ionic-angular';
import {Injectable} from '@angular/core';

@Injectable()
export class StorageService {
  constructor() {
    this.storage = new Storage(SqlStorage);
  }
}
```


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

## References

* http://ionicframework.com/docs/v2/api/platform/storage/SqlStorage/
* http://ionicframework.com/docs/v2/native/sqlite/
* http://www.joshmorony.com/build-a-todo-app-from-scratch-with-ionic-2-video-tutorial/

## Commits

* [settingsPage foundation](https://github.com/smukov/AvI/commit/3cea38ba79096bbac1eef8c044a1265c79d880a2)
* [created two services (storage and preferences) and made one inject into another](https://github.com/smukov/AvI/commit/9c93d3b1431f500ff5d454e3f00fa97d9975506c)
* [implemented PreferencesService and Settings Screen](https://github.com/smukov/AvI/commit/fcc7d4eb8ef763074e455a10ab1228374c804558)
* [cordova-sqlite-storage finally started working on emulator](https://github.com/smukov/AvI/commit/11bba804b02da37ea8b82372e2975f414c5d2f73)