# Settings Screen

The UI of our application is almost done, just a couple more screens to go. It is the perfect time to implement the Settings screen where we'll allow our users to setup the app according to their own preferences. 

We won't have a lot of settings at this time, the list will probably grow as we continue the app development, but it is always important to make the first steps. In this page we'll add three different checkbox options:
* Make me discoverable by others
* Notifications for Messages
* Notifications for Invites

We'll also set the default values for those options and make them apply once the app is run for the first time.

## Google Recommends

When I started working on this feature in my Android app, I did a quick google search and found [this](https://developer.android.com/guide/topics/ui/settings.html) official google documentation. Apparently, there's already a supper easy way to implement the full *Settings* feature in native Android, including saving & loading of the settings and supporting multiple levels of settings (master-detail). For a full guide checkout this [link](https://developer.android.com/guide/topics/ui/settings.html). I'll try to take out the most important bits that I applied in my project.



https://developer.android.com/guide/topics/ui/settings.html
https://developer.android.com/guide/topics/ui/settings.html#Fragment
https://developer.android.com/guide/topics/ui/settings.html#Defaults
https://developer.android.com/guide/topics/ui/settings.html#ReadingPrefs
https://developer.android.com/reference/android/preference/PreferenceFragment.html


You must save the XML file in the res/xml/ directory. Although you can name the file anything you want, it's traditionally named preferences.xml. 

## Conclusion

Did I just implemented the full Settings page in 5 minutes?

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-settings.png|alt=Android Settings Screen]]

## References

* https://developer.android.com/guide/topics/ui/settings.html
* https://developer.android.com/reference/android/preference/PreferenceFragment.html

## Commits

* [implemented Settings](https://github.com/smukov/AvI/commit/df0858541ba64bd5d83bbea2b374dc31918fbda1)
