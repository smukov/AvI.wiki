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

Here we are defining a new Angular 2 directive. We are have to 


##### Making the Image Rounded

If you remember when we had to create an image with rounded border in Native Android, it was so complicated that we had to import a 3rd party library to our project. 

With ionic, creating a rounded image is pretty straightforward - all you need to do is set `style="border-radius:50%;"`.






 selector: '[my-dir]' // <-- [my-dir] because it's an attribute
})                     // Could be my-dir, [my-dir], .my-dir

http://blog.appweplay.com/2016/01/creating-custom-components-in-ionic2.html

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