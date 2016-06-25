# Adding New Icons

In this page we'll see where to find icons for our ionic2 app and how to use them. We'll also update our navigation drawer (menu) with new icons.

## Finding and Using the Icons

Ionic Framework provides a large set of icons, specially designed for each mobile platform (iOS, Android, and Windows Phone). You can easily use these icons with the following code:

```html
<ion-icon name="alarm"></ion-icon>
```

Using the icons in this way will make them adjust their style depending on the platform that your app is being run. However, you also override this and set the style for each platform explicitly:

```html
<ion-icon ios="ios-alarm" md="md-alarm"></ion-icon>
```

All icons will be black by default, however, you can change their colors very easily:

```html
<ion-icon name="alarm" style="color:red"></ion-icon>
```

The full list of available icons can be found at this [link](http://ionicframework.com/docs/v2/ionicons/).

## Adding icons to Navigation Drawer

Now that we know where to find the icons, and how to use them, let's update our menu a little bit.

Firstly, let's break down the menu options into two sections: `primaryPages` and `settingsPages`. We'll do this in our **app.js** file.

[Source Code](https://github.com/smukov/AvI/blob/7adea586535efe9c84f6655b33ecbf54a662449e/Ionic/app/app.js)
```javascript
this.primaryPages = [
  { title: 'My Profile', component: ProfilePage, icon: 'person' },
  { title: 'Contact', component: ContactPage, icon: 'people' }
];

this.settingsPages = [
  { title: 'Settings', component: Page1, icon: 'settings' },
  { title: 'Send Feedback', component: Page3, icon: 'send'}
];
```

We'll also add another property to our menu option objects called `icon`, in which we'll define the icons that our menu options are going to have.

## References

* http://ionicframework.com/docs/v2/api/components/item/Item/
* http://ionicframework.com/docs/v2/ionicons/

## Commits

* https://github.com/smukov/AvI/commit/48c9aaa19f60bc16285b9d0572dedd2a42e94d21