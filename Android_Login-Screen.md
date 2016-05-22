# Login Activity

Now that we have setup our application, and applied a custom theme to it, it's time to start adding new `Acitivities` (i.e. Screens). We are going to start with a **Login Screen**, which should be the first screen that appears to our user when they install the app. It should provide them with an option to Log In with their Facebook, LinkedIn or Google accounts, and uniquely identify them among other users.

## Android Application Templates

Android Studio provides us with many different application templates that we can use to jump start our development. Application templates create basic Android application modules that you can immediately run and test on your Android device. We've already used one of the **Activity Templates** when we first created the project, that was the **Navigation Drawer Activity**, and this time we'll use the **Login Activity**. There are other types of templates as well, not just the **Activity Templates**. This is the full list of different template types you can use from Android Studio:

* AIDL
* Activity
* Folder
* Fragment
* Google
* Service
* UI Component
* Wear
* Widget
* XML
* Other

### Login Activity Template

This activity template provides input fields and a sample implementation of an [AsyncTask](https://developer.android.com/reference/android/os/AsyncTask.html) that asks users to login or register with their credentials.

This template includes:

* Recommended user interface for requesting login information
* `AsyncTask` implementation for handing network operations separately from the main user interface thread
* Progress indicator during network operations

We'll use this template to get started and then we'll customize it and extend it further to eventually provide options to log in with Facebook, LinkedIn or Google accounts. You can read more about Android Templates on [Using Code Templates](http://developer.android.com/tools/projects/templates.html) official documentation page.

### Creating Login Activity from Template

To create a new activity from a template, while in Android Studio go to **File > New > Activity > Login Activity**. 

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-new-activity.png|alt=Android New Activity]]

Which will then show you a new dialog where you can edit the basic settings for the new activity.

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-new-login-activity.png|alt=Android New Login Activity]]

Once you click *Finish* on the dialog above, the Android Studio will create `LoginActivity.java` and `activity_login.xml`, which are the logic and the layout for this new activity. Android studio will also add some new strings to `strings.xml` and will edit the `AndroidManifest.xml` file to include the new activity by adding the code below:

```xml
<!-- To auto-complete the email text field in the login form with the user's emails -->
<uses-permission android:name="android.permission.GET_ACCOUNTS" />
<uses-permission android:name="android.permission.READ_PROFILE" />
<uses-permission android:name="android.permission.READ_CONTACTS" />

<!-- code omitted for brevity -->

<!-- the new LoginActivity we just created -->
<activity
    android:name=".LoginActivity"
    android:label="@string/title_activity_login"></activity>
```

However, when you run the app the `LoginActivity` won't be the first activity that will open, that will still be the old activity. In order to change this and make the new activity to open first, in the `AndroidManifest.xml` you need to set the appropriate `<intent-filter>`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.thesis.smukov.anative">

    <!-- To auto-complete the email text field in the login form with the user's emails -->
    <uses-permission android:name="android.permission.GET_ACCOUNTS" />
    <uses-permission android:name="android.permission.READ_PROFILE" />
    <uses-permission android:name="android.permission.READ_CONTACTS" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity
            android:name=".NavigationActivity"
            android:label="@string/app_name"
            android:theme="@style/AppTheme.NoActionBar">
            <intent-filter>
                <action android:name="com.thesis.smukov.MAINACTIVITY" />

                <category android:name="android.intent.category.DEFAULT" />
            </intent-filter>
        </activity>
        <activity
            android:name=".LoginActivity"
            android:label="@string/app_name">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

* `ACTION_MAIN` action indicates this is the main entry point and does not expect any intent data.
* `CATEGORY_LAUNCHER` category indicates that this activity's icon should be placed in the system's app launcher.

> Note to myself: Should I show the main launcher, and then if it's not login, show the sign in page, or other way around?
http://stackoverflow.com/questions/10042702/which-activity-should-come-up-first-defined-as-launcher
http://stackoverflow.com/questions/32937898/trouble-understanding-how-to-set-my-login-activity-to-the-launcher-activity-in-t

## Adding Buttons for Different Accounts

## Conclusion

## References

* [Using Code Templates](http://developer.android.com/tools/projects/templates.html)