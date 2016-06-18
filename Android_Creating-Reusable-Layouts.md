# Reusable Layouts

In the previous post I mentioned how I imported a 3rd party library called ['CircularImageView`](https://github.com/hdodenhof/CircleImageView) that I plan to use to display a user's profile image with a circular border. In this post I'm going to use that `CircularImageView`, together with `TextView` to create a reusable layout, that I can then use in multiple places throughout my app.

## Creating a reusable layout

First, I'm going to create a new file called **res/layout/profile_header.xml** that will be my reusable layout. I'll choose a horizontal `LinearLayout` for it, and I'll add the `CircularImageView` and the `TextView` to it. Below you can see the full code for the layout.

[Source Code](https://github.com/smukov/AvI/blob/61175a3d79e1ad0f9903f02bf581839e51546c72/Android/app/src/main/res/layout/profile_header.xml)
```xml


Create a profile title view with a circular image, and a textview next to it to the right, bolded maybe.

https://developer.android.com/training/improving-layouts/reusing-layouts.html

https://github.com/smukov/AvI/commit/61175a3d79e1ad0f9903f02bf581839e51546c72


## References

* https://developer.android.com/training/improving-layouts/reusing-layouts.html
* https://developer.android.com/guide/components/fragments.html#CommunicatingWithActivity
