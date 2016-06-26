# Chat Activity

Now that we have the Contact screen ready, it's only natural to continue with a Chat screen that we'll use to communicate with our contacts.

## Creating a new Activity

We'll start by creating a basic activity using the Android Studio's wizard. If we go to **File > New > Activity > Basic Activity** we'll be presented with a screen similar to the one below.

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-chat-activity-1.png|alt=Create Chat Activity]]

After we specify the name of the new activity, we can also specify something called a *Hierarchical Parent*. This will tell Android Studio to automatically provide the default implementation for the "Up" button for this activity. We are setting this value to our `NavigationActivity`, which means that when a users presses the "Up" or "Back" button, he'll be taken to `NavigationActivity` screen.

All that this feature really does is adding the below meta-data to the new activity in **AndroidManifest.xml**.

```xml
<meta-data
  android:name="android.support.PARENT_ACTIVITY"
  android:value="com.thesis.smukov.anative.NavigationActivity" />
```

## Chat Activity Implementation

As I usually do with everything I need to implement for the first time, I searched the web a little bit for existing ideas and solutions on how to create the Chat Activity in Android. After going through a few resources, I got really lucky by finding the [following post](http://www.codeproject.com/Tips/897826/Designing-Android-Chat-Bubble-Chat-UI) created by JoCodes on CodeProject. His sample code gave me a great start for this activity, and he has provided everything you might need, even the **Nine-patch** resources for the chat bubbles.

As this application continues to grow I'll certainly make a lot of changes to the code provided in the CodeProject's post that I mentioned, but for now, I'll use a lot of the code as is. Firstly, I added the two nine-patch images (`in_message_bg` and `out_message_bg`) to my **drawable** folder. I added the `[ChatMessage.java](https://github.com/smukov/AvI/blob/963428361aef82262728f116f294733a4761e38a/Android/app/src/main/java/com/thesis/smukov/anative/Chat/ChatMessage.java)`, and `[list_item_chat_message.xml](https://github.com/smukov/AvI/blob/963428361aef82262728f116f294733a4761e38a/Android/app/src/main/res/layout/list_item_chat_message.xml)` code without making any changes to them.

#### Nine-patch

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
* https://github.com/smukov/AvI/commit/aaaf3167f7d1b58c532a5dbec629eeeae0c60689