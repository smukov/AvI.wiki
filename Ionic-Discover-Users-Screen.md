# Discover Users Screen

I envisioned my app as a social app that will connect nearby users that have similar interests and goals. To achieve this functionality I need to offer my users a way to discover such users in their vicinity, and send them a contact request so they can start communicating. For this I decided to implement a Discover Users screen that will show the list of nearby users. The user will be able to swipe through this list and send the contact requests to other users. Let's see how I implemented the UI for this screen.

## Laying out the foundation

I won't go again through the steps of adding new pages to the app, and the process of laying out the foundation for our Discover Users screen. Instead, you can checkout [this](https://github.com/smukov/AvI/commit/207fd8d684e0481e1352d21b898d2dfea8025195) commit and see the code for yourself.

## The sliding functionality

The key component in this screen will be `ion-slides`. The `ion-slides` component is a multi-section container. Each section can be swiped or dragged between. It contains any number of `ion-slide` components. We'll use this component to show the list of nearby users through which our user can swipe through. You can see below the code snippet from the **discoverUsersPage.html**:

[Source Code](https://github.com/smukov/AvI/blob/2e0e9d79d7669024f5d3fd19d0aba0d424e6476d/Ionic/app/pages/discoverUsersPage/discoverUsersPage.html)
```html
  <ion-slides #slider
    (ionDidChange)="onSlideChanged()"
    [options]="sliderOptions"
    >
    <ion-slide *ngFor="let usr of users" class="user-slide">
      <profile-header
        [fullName]="usr.getFullName()"
        [profileImage]="usr.profileImage"
        ></profile-header>

      <ion-list no-lines style="margin-top:10px">
        <ion-item>
          <p>{{usr.employment}}</p>
        </ion-item>
        <ion-item class="no-bottom-border">
          <p>{{usr.education}}</p>
        </ion-item>
        <ion-item>
          <p class='section-name'>Interests</p>
          <p>{{usr.interests}}</p>
        </ion-item>
        <ion-item>
          <p class='section-name'>Knowledgeable In</p>
          <p>{{usr.knowledgeable}}</p>
        </ion-item>
        <ion-item>
          <p class='section-name'>Goals</p>
          <p>{{usr.currentGoals}}</p>
        </ion-item>
      </ion-list>
    </ion-slide>
    <ion-slide style="padding-bottom:50px;">
      No More Users Nearby
    </ion-slide>
  </ion-slides>
```

Above, we are using the `ngFor` to loop through nearby users and create a `ion-slide` component for each one, displaying the user details. Pretty simple, and similar to the `ion-list` and `ion-item` components. 

We also have an additional, final slide. This slide will always be in the `ion-slides` component, and it will always be the last slide, showing the *"No More Users Nearby"* message.

#### Slide alignment

You may notice the class `user-slide` that is added to the `ion-slide` components inside the `ngFor`. This class is used to prevent the automatic centering of the slide content to the middle of the screen. This is achieved through following code in our **discoverUsersPage.scss**:

[Source Code](https://github.com/smukov/AvI/blob/2e0e9d79d7669024f5d3fd19d0aba0d424e6476d/Ionic/app/pages/discoverUsersPage/discoverUsersPage.scss)
```scss
.user-slide .slide-zoom {
  height: 100%;
}
```

## Adding the FABs

We need a way for users to accept or discard the users they see. For this, we are going to add two FABs (Floating Action Buttons). Here's the code:

[Source Code]()
```html
  <button #btnDismiss fab fab-bottom fab-right secondary style="margin-bottom:75px; z-index: 100;"
    (click)="onBtnDismissClicked()"
    @fabState="btnState">
    <ion-icon name="close"></ion-icon>
  </button>
  <button #btnAccept fab fab-bottom fab-right secondary style="z-index: 100;"
    (click)="onBtnAcceptClicked()"
    @fabState="btnState">
    <ion-icon name="checkmark"></ion-icon>
  </button>
```

There's a few interesting things in this code snippet. The first one is the `margin-bottom:75px` style that is applied to the `btnDismiss`. This is added so that this button would be above the `btnAccept`.

The second thing to note is also a style setting, it's the `z-index: 100`. We needed to add this value so that our FABs would be visible above the slides.

The last thing is the `@fabState="btnState"` attribute. This is the 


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
