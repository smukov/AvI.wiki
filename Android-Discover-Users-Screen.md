# Discover Users Screen

I envisioned my app as a social app that will connect nearby users that have similar interests and goals. To achieve this functionality I need to offer my users a way to discover such users in their vicinity, and send them a *contact request* so they can start communicating. For this I decided to implement a *Discover Users* screen that will show the list of nearby users. The user will be able to swipe through this list and send the meeting requests to other users. Let's see how I implemented the UI for this screen.

## Available Resources

Again, Android's maturity is proving to be a great advantage. I managed to find an [official documentation](https://developer.android.com/training/animation/screen-slide.html) that literally hold your hand and guides you through the process of creating an activity with a list of full screen fragments that you can swipe through - exactly what I had in mind.

You can find the original post [here](https://developer.android.com/training/animation/screen-slide.html), but I'm also going to cover some key things that I had to do in order to make it work in my application.

## Create User Layout

## Create the Fragment

## Create a Slider Layout

## Create a Slider Activity

## Conclusion

This wasn't a walk in a park really, but it could have been worse. Android's maturity came into play once more, since I found a detailed [documentation](https://developer.android.com/training/animation/screen-slide.html) that guides me through the steps of creating an activity with a list of full screen fragments that you can swipe through. However, I did had some problems to implement a dynamic `ViewPager` from which I can remove pages and slide to next one simultaneously, without leaving garbage.

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-discover-users.png|alt=Discover Users Screen]]

## References

* https://developer.android.com/training/animation/screen-slide.html

## Commits

* [DiscoverUsers page foundation and basic functionality](https://github.com/smukov/AvI/commit/c279c5f60b69b0402564c87fbe159712e5c3fe89)
* [implemented dynamic ViewPager in DiscoverUserPages activity](https://github.com/smukov/AvI/commit/675182c73e4f0656cfaefb60277181cf65945a06)
* [fixed the fab animations](https://github.com/smukov/AvI/commit/de70fe0900450450f8775d15612ded9063123490)