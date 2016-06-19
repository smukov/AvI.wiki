# Creating Reusable Component

Similarly as we did with [Android Native](https://github.com/smukov/AvI/wiki/Android_Creating-Reusable-Layouts), we are going to create a reusable component in Ionic2 as well called `ProfileHeader`. We are going to use this component in *My Profile* and *Contact* screens.

## Creating the Component

Our plan is to actually create an Angular2 directive, that we'll be able to use in our pages, and it would output for us a circular image of the user, and the user's name. 

We'll start by adding the **components** directory inside the **app/pages** directory. Why inside the **app/pages**? Simply because I'm not yet sure how to add new directory outside of **pages**, that will contain JavaScript, and that will be properly compiled by gulp.

Inside the **components** directory we'll create a new file **profileHeader.js** with the following content:

[Source Code](https://github.com/smukov/AvI/blob/022b85ed27885935bf12e4bdd716db77e1de6bd6/Ionic/app/pages/components/profileHeader.js)
```javascript
import {Component} from '@angular/core';

@Component({
  selector: 'profile-header',
  template:
  `
  <div class="content-center-left">
    <img src="build/img/hugh.png" style="border-radius: 50%; width: 60px; height: 60px;">
    <span class="profile-header">{{fullName}}</span>
  </div>
  `
})
export class ProfileHeader {
  constructor() {
    this.fullName = 'Dr. House';
  }

  setFullName(fullName){
    this.fullName = fullName;
  }
}
```

Here we are defining a new Angular 2 directive. It's all pretty intuitive here, except maybe for the `selector` property in `@Component` decorator. This property is very important as it is used to identify this component's name. This basically means that when we set `selector: 'profile-header'`, that we are going to use this component in our code like this `<profile-header></profile-header>`.

If the component was intended to be an attribute we would define it like `selector: [profile-header]`. And if it was to be used as a class, its definition would be `selector: .profile-header`.

##### Making the Image Rounded

If you remember when we had to create an image with rounded border in Native Android, it was so complicated that we had to import a 3rd party library to our project. 

With ionic, creating a rounded image is pretty straightforward - all you need to do is set `style="border-radius:50%;"` on the `img` element.

## Adding the Component to a Page

We'll add the component to a page:

[Source Code](https://github.com/smukov/AvI/blob/022b85ed27885935bf12e4bdd716db77e1de6bd6/Ionic/app/pages/profilePage/profilePage.htmll)
```html
<!-- code omitted for brevity -->

<ion-content padding class="profilePage">
  <profile-header></profile-header>
</ion-content>
```

However, this won't be enough to render properly the component within a page. We need to do a few more things in the page's controller:

[Source Code](https://github.com/smukov/AvI/blob/386f638c57bb7e5fe4adff2d476d11b7b6342c76/Ionic/app/pages/profilePage/profilePage.js)
```javascript
import {Component} from '@angular/core';
import {ProfileHeader} from '../components/profileHeader';

@Component({
  templateUrl: 'build/pages/profilePage/profilePage.html',
  directives: [ProfileHeader]
})
export class ProfilePage {
  constructor() {

  }
}
```

We had to import the `ProfileHeader` component explicitly, and add it to the `directives` array for this page, in order for the `<profile-header></profile-header>` code to be properly complied and rendered out.

## Obtaining a reference to the Component

We often want to obtain a reference to the component in order to be able to customize it further, and perform some actions on it. We'll obtain a reference to our `profile-header` component in this section.

Firstly, we need to add a unique identifier to the component

[Source Code](https://github.com/smukov/AvI/blob/022b85ed27885935bf12e4bdd716db77e1de6bd6/Ionic/app/pages/profilePage/profilePage.htmll)
```html
<!-- code omitted for brevity -->

<ion-content padding class="profilePage">
  <profile-header #header></profile-header>
</ion-content>
```

By adding the `#header` to the directive, `header` is now the `id` of this component within the current page. We need to update our page controller and obtain the reference using this `id`.

[Source Code](https://github.com/smukov/AvI/blob/022b85ed27885935bf12e4bdd716db77e1de6bd6/Ionic/app/pages/profilePage/profilePage.js)
```javascript
import {Component, ViewChild} from '@angular/core';
import {ProfileHeader} from '../components/profileHeader';

@Component({
  templateUrl: 'build/pages/profilePage/profilePage.html',
  directives: [ProfileHeader],
  queries: {
    header: new ViewChild('header')
  }
})
export class ProfilePage {
  constructor() {

  }

  ionViewWillEnter(){
    this.header.setFullName("Dr. Gregory House");
  }
}
```

We are using the AngularJS 2 way to obtain a child of the component using the `ViewChild`. The `header` that we are providing the `ViewChild` is the `id` that we previously assigned to the component. 

##### Alternative ViewChild Usages

We could as well call `ViewChild` as `ViewChild(ProfileHeader)` and not use the `id` at all.

Or, we can obtain an array of children by calling the `ViewChildren(ProfileHeader)`.

##### ViewChild undefined in constructor

 

header: new ViewChild('header') - undefined in constructor.

Use lifecycle events: http://ionicframework.com/docs/v2/api/components/nav/NavController/

ViewChild(ren): 
http://stackoverflow.com/questions/36345618/angular-2-get-reference-to-a-directive-used-in-a-component
https://angular.io/docs/ts/latest/cookbook/component-communication.html

## References

* https://angular.io/docs/ts/latest/cookbook/component-communication.html
* http://ionicframework.com/docs/v2/api/components/nav/NavController/
* http://ionicframework.com/docs/v2/faq/

## Commits

* https://github.com/smukov/AvI/commit/66477c0f9a3342f823f70972be56e762b1f7ca52
* https://github.com/smukov/AvI/commit/386f638c57bb7e5fe4adff2d476d11b7b6342c76
* https://github.com/smukov/AvI/commit/022b85ed27885935bf12e4bdd716db77e1de6bd6