# Add Library Dependency

For a new [Discover Users](https://github.com/smukov/AvI/wiki/Android-Discover-Users-Screen) page that I was developing, I needed to use [Gson](https://github.com/google/gson). Gson is a Java serialization/deserialization library that can convert Java Objects into JSON and back. Gson isn't available in your Android project by default, and you need to add it as library dependency. Let's see how do that.

First, in Android Studio, click on **File > Project Structure...**:

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-adding-library-1.png|alt=Adding Library Dependency 1]]

Next, click on **Dependencies** tab in a Project Structure window that opened. And then click on the green **+** (plus) icon and select **1. Library Dependency**:

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-adding-library-2.png|alt=Adding Library Dependency 2]]

Now in the **Choose Library Dependency** window start typing the name of the library that you want to add - in my case this was "gson". Select the desired library among the offered choices and click **OK**.

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-adding-library-3.png|alt=Adding Library Dependency 3]]

That's it. The library will now be usable within your Android project.