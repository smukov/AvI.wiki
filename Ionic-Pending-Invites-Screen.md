# Pending Invites Screen

On this screen users will see all the invitations to connect that they received from other users of the app. Here the user will be able to tap on rows to see details of the contacts (like in [My Contacts](https://github.com/smukov/AvI/wiki/Ionic-Contacts-Screen) screen). However, we'll also give the user a cool functionality to quickly swipe left or right to dismiss or accept the invitation on the fly.

## Adding the Pending Invites page

I won't describe again how to add the new page to Ionic2 application. I've covered this many time before. Instead, you can check out the following [commit](https://github.com/smukov/AvI/commit/3a3f619a0276b6c9c00e8dbcb9913921272b46f3) to see all the required changes.

## Row Swipe Functionality

Now that we added the base code, let's make some small changes to it in order to make the contact rows swipeable:

[Source Code](https://github.com/smukov/AvI/blob/aae85ad046e0dd86097e41940c6e35125a62ca49/Ionic/app/pages/pendingInvitesPage/pendingInvitesPage.html)
```html
<ion-list>
  <ion-item-sliding *ngFor="let cnt of contacts">

    <ion-item (click)="openInvite(cnt)">
      <profile-header [fullName]="cnt.getFullName()" [profileImage]="cnt.profileImage"></profile-header>
      <p style="margin-top:10px">{{cnt.employment}}</p>
      <p>{{cnt.education}}</p>
    </ion-item>

    <ion-item-options side="left">
      <button favorite (click)="acceptInvite(cnt)">Accept</button>
    </ion-item-options>

    <ion-item-options side="right">
      <button danger (click)="dismissInvite(cnt)">Dismiss</button>
    </ion-item-options>

  </ion-item-sliding>
</ion-list>
```

As you can see, I've wrapped my row layout inside the `ion-item-sliding` component. This component gives the row the sliding/dragging functionality. The row layout is still in the `ion-item` component. 

The `ion-item-options` component is used to add buttons that will appear when a row is dragged to one side. You can specify multiple buttons in each `ion-item-options` component, and you can add icons to them as well. To specify when and where the buttons will appear, you can use the `side="left|right"` property.

You can see the official ionic2 documentation for `ion-item-sliding` [here](http://ionicframework.com/docs/v2/api/components/item/ItemSliding/).

## Conclusion

The code for this page is 90% similar the same as the [My Contacts](https://github.com/smukov/AvI/wiki/Ionic-Contacts-Screen) page implementation since the addition of sliding functionality required minimal effort. Because of this, the implementation of this page was extremely fast, faster and simpler than with Native Android. However, I did found one limitation that I didn't had with Native Android (p.s. keep in mind that I used a 3rd party library for this feature in [Android](https://github.com/smukov/AvI/wiki/Android-Pending-Invites-Screen)). I couldn't trigger the `accept` and `dismiss` functions with a swipe gesture only, and the user is still required to click on a button that appears below the row.

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/ionic-pending-invites.png|alt=Pending Invites Screen]]

## References

* http://ionicframework.com/docs/v2/components/#sliding-list
* http://ionicframework.com/docs/v2/api/components/list/List/
* http://ionicframework.com/docs/v2/api/components/item/ItemSliding/

## Commits

* [PendingInvites page foundation](https://github.com/smukov/AvI/commit/3a3f619a0276b6c9c00e8dbcb9913921272b46f3)
* [added sliding functionality to Pending Invites list](https://github.com/smukov/AvI/commit/aae85ad046e0dd86097e41940c6e35125a62ca49)
* [implemented accept and dismiss invite buttons](https://github.com/smukov/AvI/commit/299884cc13f8459c33c9e6ccad4f1129c1946aea)
* [removed redundant parameter](https://github.com/smukov/AvI/commit/fefca3f643c326cd03907265d0a78ffc429d0cd6)