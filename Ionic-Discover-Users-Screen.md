# Discover Users Screen

I envisioned my app as a social app that will connect nearby users that have similar interests and goals. To achieve this functionality I need to offer my users a way to discover such users in their vicinity, and send them a contact request so they can start communicating. For this I decided to implement a Discover Users screen that will show the list of nearby users. The user will be able to swipe through this list and send the contact requests to other users. Let's see how I implemented the UI for this screen.

## Laying out the foundation

I won't go again through the steps of adding new pages to the app, and the process of laying out the foundation for our Discover Users screen. Instead, you can checkout [this](https://github.com/smukov/AvI/commit/207fd8d684e0481e1352d21b898d2dfea8025195) commit and see the code for yourself.

## ion-slides

// prevents the slide content from being centered in the middle

putting the fabs above the slides

## wiring the fabs

## Animation explain in different page 

(or better not, just explain what you did, and show the link to full article)

## Conclusion

Less problem with removal of slides than with Android Native approach. I'd say that this was easier than Android Native implementation of the same screen. 

## References

* http://idangero.us/swiper/api/#.V46RHLh96Ul
* http://ionicframework.com/docs/v2/api/components/slides/Slide/
* http://ionicframework.com/docs/v2/api/components/slides/Slides/
* https://github.com/driftyco/ionic/issues/7089

## Commits 

* [discoverUsersPage foundation](https://github.com/smukov/AvI/commit/207fd8d684e0481e1352d21b898d2dfea8025195)
* [started implementing the slides](https://github.com/smukov/AvI/commit/7f0cd21873f03b6540d76cce39d16e404a930a50)
* [got the FABs above the slides](https://github.com/smukov/AvI/commit/278ab2f962cfe33746053abcbb6e2026526ef2e7)
* [wired the FAB buttons](https://github.com/smukov/AvI/commit/f30b641d98fd03c63dcb2d0314e0bd5393e438b2)
* [FABs show/hide animations and slide alignments](https://github.com/smukov/AvI/commit/2e0e9d79d7669024f5d3fd19d0aba0d424e6476d)
