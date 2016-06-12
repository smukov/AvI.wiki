# Login Activity

After we've implemented the Login Activity (at least the UI part) for Android Native application, it's time to do the same in Ionic2. We'll again focus on the UI part, making sure that the Ionic2 version looks similar to the Native one, and we'll leave the authentication logic for some other time. Let's get started.

## Adding a new page

Let's start first by adding the new project folder called **loginPage** that we'll add inside the **app/pages** folder. We will follow the same project structure, that the default Ionic2 project has set for us, by adding the three files called **loginPage.html**,**loginPage.js** and **loginPage.scss**. Below you'll see the initial code for all three documents:

**loginPage.html**
```html
<ion-navbar *navbar primary>
  <ion-title>
    Ionic
  </ion-title>
</ion-navbar>

<ion-content padding class="loginPage">
</ion-content>
```

**loginPage.js**
```javascript
import {Component} from '@angular/core';

@Component({
  templateUrl: 'build/pages/loginPage/loginPage.html'
})
export class LoginPage {
  constructor() {
  }
}
```

**loginPage.scss**
```css
.loginPage {
}
```

In future, we'll pretty much always add the same code initially for every page that we want to add, just changing the title of the page. Soon, we'll start customizing this code, but first we want to make this page be the first page that shows up when we open the application. We'll make this happen by importing the page to the **app.js** file with

```javascript
import {LoginPage} from './pages/loginPage/loginPage';
```
and assigning it as the `rootPage` of the application.

```javascript
this.rootPage = LoginPage;
```

Now, we can proceed with `LoginPage` customizaton.

## Setting up the layout

## Making the Login Page the first page of the application

## Navigation

