## My Contacts Screen

In this page we'll talk about the My Contacts screen, what it will represent and how to implement it. 

The My Contacts screen is a standard `ListActivity` that you can find in almost every Android application. These are screens that mainly consist of one `ListView` that takes all, or at least most of the screen real estate. My Contacts page will contain the list of all of our contacts that we added through our application. 

As always, for now, we are just implementing the user interface part and the minimal logic to make it all run.

## `ListFragment` vs `ListActivity`

My Contacts page will be a `ListFragment`, which is almost as same as `ListActivity`. The only key difference is that a `Fragment`, and also `ListFragment`, can be hosted inside of an `Activity`. We already covered fragments [here](https://github.com/smukov/AvI/wiki/Android_Menu-and-Navigation#what-are-fragments). 

All that I will talk about here can be applied to `ListActivity`. The reason why I went with `ListFragment` for my implementation is purely due to a fact that I want to host it inside my `NavigationActivity` and avoid creating a separate `Activity.





#### Changing the Page Title

I wanted to quickly cover here this feature that I haven't mentioned before, but it's quite useful for improving user experience. You will find all the changes that I had to made to my project in this [commit](https://github.com/smukov/AvI/commit/fdc1be9fb75d59e4c57754fbe708639b7d1a8a63). 

The key takeaway is that your `Activity` has a `setTitle(..)` method, that you can use to change the title of the current page. You'll see in the screenshot below that I changed the title to "My Contacts" for this screen.

## Conclusion

Since I already implemented the [Chat Screen](https://github.com/smukov/AvI/wiki/Android-Chat-Screen), which is also a `ListActivity`, I was able to apply a very similar solution in this case as well. I created this code in about 30 minutes.

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/droid-contacts-list.png|alt=Contacts List]]

## References

* https://developer.android.com/reference/android/app/ListFragment.html

## Commits

* [implemented basic Contacts page](https://github.com/smukov/AvI/commit/05bd632db186ad93875544dd47f960474b684276)
* [changing screen title based on open fragment](https://github.com/smukov/AvI/commit/fdc1be9fb75d59e4c57754fbe708639b7d1a8a63)