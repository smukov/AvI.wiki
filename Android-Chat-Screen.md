# Chat Activity

Now that we have the Contact screen ready, it's only natural to continue with a Chat screen that we'll use to communicate with our contacts.

## Creating a new Activity

We'll start by creating a basica activity using the Android Studio's wizard. If we go to ** File > New > Activity > Basic Activity** we'll be presented with a screen similar to the one below.

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-chat-activity-1.png|alt=Create Chat Activity]]

After we specify the name of the new activity, we can also specify something called a *Hierarchical Parent*. This will tell Android Studio to automatically provide the default implementation for the "Up" button for this activity. We are setting this value to our `NavigationActivity`, which means that when a users presses the "Up" or "Back" button, he'll be taken to `NavigationActivity` screen.

All that this feature really does is adding the below meta-data to the new activity in **AndroidManifest.xml**.

```xml
<meta-data
  android:name="android.support.PARENT_ACTIVITY"
  android:value="com.thesis.smukov.anative.NavigationActivity" />
```

## Customizing it

## Enabling the Action Bar

## Conclusion

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-chat-activity-2.png|alt=Chat Activity]]

## References

* https://developer.android.com/guide/topics/graphics/2d-graphics.html#nine-patch
* http://www.codeproject.com/Tips/897826/Designing-Android-Chat-Bubble-Chat-UI

## Commits

* https://github.com/smukov/AvI/commit/963428361aef82262728f116f294733a4761e38a
* https://github.com/smukov/AvI/commit/76da9279b1bb45729b7fe47f33581644d4281934
* https://github.com/smukov/AvI/commit/511024cd3b1a60bf04fb3361dbb0a3a59c9bb88c