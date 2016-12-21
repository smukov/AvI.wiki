## Issues

In browser everything worked fine, but on a device I got the error `Illegal Access` when `Geolocation` plugin was trying to access the device's location. 

I fixed it by adding the below code to **plugins/android.json** file:

```
{
    "xml": "<feature name=\"Geolocation\"><param name=\"android-package\" value=\"org.apache.cordova.geolocation.Geolocation\" /></feature>",
    "count": 1
}
```

I found this info in **plugins\cordova-plugin-geolocation\plugin.xml** file.

This means that my `plugin add` CLI code is still broken and is not properly updating `android.json` file. At least it added the permissions to `AndroidManifest.xml` and copied over to Android project the required code for the plugin.

## Commits

* [implemented GeoLocation plugin, and obtaining and storing of user location to firebase](https://github.com/smukov/AvI/commit/23e56dbfe5aa46b17e829621bae3b622fbf6cbdb)
* [added logic for distance calculation. Added distance to Discover Users page](https://github.com/smukov/AvI/commit/c0c85062bd3d698cf814a4b84f73e9291712e1ca)
* [added distance to Contact page](https://github.com/smukov/AvI/commit/d35574da50a3343d779810532acfbc75181763e9)

## Resouces

* http://ionicframework.com/docs/v2/native/geolocation/ ($ ionic plugin add cordova-plugin-geolocation)