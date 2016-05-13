# Project Structure

Let's go over the Android project structure, we'll start with how the **Android Studio** is setting up the project structure to give us a clean overview of the important files within our projects.

## Android Project View

As already mentioned, Android Studio will set the *Android* Project View as the default view when you initially create a project. This view shows a flattened version of your project's structure that provides quick access to the key source files of Android projects and helps you work with the new [Gradle-based build system](http://developer.android.com/sdk/installing/studio-build.html). The Android project view:

* Groups the build files for all modules at the top level of the project hierarchy.
* Shows the most important source directories at the top level of the module hierarchy.
* Groups all the manifest files for each module.
* Shows resource files from all Gradle source sets.
* Groups resource files for different locales, orientations, and screen types in a single group per resource type.

#### Enabling the Android Project View

If the Android Project View is not enabled by default in your Android Studio, you can enable it by clicking **Project** and selecting **Android**, as shown in the image below.

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-studio-project-view.png|alt=Android Project View]]

#### Using the Android Project View

The Android project view shows all the build files at the top level of the project hierarchy under **Gradle Scripts**. Each project module appears as a folder at the top level of the project hierarchy and contains these three elements at the top level:

* `java/` - Source files for the module.
* `manifests/` - Manifest files for the module.
* `res/` - Resource files for the module.

Below you can see the difference in normal Project View (left), and the Android Project View (right). Note that Android Project View doesn't represent the structure of the project on disk itself.

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-studio-project-view-2.png|alt=Android Project View]]

## Android Manifest

http://developer.android.com/guide/components/fundamentals.html#Manifest

## Gradle Scripts

http://developer.android.com/tools/building/configuring-gradle.html

## Resources

http://developer.android.com/guide/components/fundamentals.html#Resources

## Java Code

## References

* http://developer.android.com/sdk/installing/studio-androidview.html
* http://developer.android.com/guide/components/fundamentals.html#Manifest
* http://developer.android.com/tools/building/configuring-gradle.html
* http://developer.android.com/guide/components/fundamentals.html#Resources