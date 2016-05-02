# Menu

In this post I'm going to write about implementing a "side menu" inside the Ionic app. My Native Android version already has this menu since it was created from a template, but for Ionic I have to implement it on my own - luckily, that's not too hard. 

## Menu Interface Template

Creating a menu involves creating an HTML template for that menu's interface. For this I created a new **app.html** file within the **app** folder and added the following code.

[Source Code](https://github.com/smukov/AvI/blob/075de809d40259107f6474ee258759d5d5f3ac8b/Ionic/app/app.html)
```
<ion-menu [content]="content">
 <ion-toolbar>
   <ion-title>Menu</ion-title>
 </ion-toolbar>
 <ion-content>
   <ion-list>
     <button ion-item *ngFor="#p of pages" (click)="openPage(p)">
       {{p.title}}
     </button>
   </ion-list>
 </ion-content>
</ion-menu>

<ion-nav id="nav" #content [root]="rootPage"></ion-nav>
```

The last line (apart from the `#content`) was already set inside the **app.js** file as the app's template. Everything within `<ion-menu>` tags is the HTML code for the side menu that will be displayed. Let's explain this code a little bit by starting with the following piece:

```
<ion-nav id="nav" #content [root]="rootPage"></ion-nav>
```

By adding the `#content` to `<ion-nav>` we are creating a local variable called **content** which references this component. We are then using this variable to set the `<ion-nav>` as the content property of the `<ion-menu>` through the following piece of code: `[content]="content"`.

With the `[root]="rootPage"` we are setting the root property to the **rootPage** variable which we'll later define in the **app.js** file.

Next, let's move on to this piece of code:

```
 <ion-list>
   <button ion-item *ngFor="#p of pages" (click)="openPage(p)">
     {{p.title}}
   </button>
 </ion-list>
```

So, within the `<ion-content>`, which is obviously the content of our menu, we are declaring a list of buttons for each page within the **pages** variable that we'll define inside the **app.js** file as well. 

`ngFor` will create a button for each page we defined in the constructor earlier (like `ng-repeat` in Angular 1), the * syntax means it will create an embedded template for each of the pages (it won’t render out the exact code we have above to the DOM, instead it will use the templates created), and by using `#p` we are able to keep a reference to a specific page, which we pass into the `openPage` function (defined in **app.js** file) when the button is clicked.

Next, let's move on to the **app.js** file.

## Adding the Menu to the Main Component (App.js)

 
 
## References

I have to mention Josh Morony and his amazing [blog post](http://www.joshmorony.com/ionic-2-first-look-series-your-first-ionic-2-app-explained/) which helped me a lot with the implementation of this menu, and not only that, it helped me quickly understand some of the Ionic2 and Angular2 key implementation details.


1. Create an App.html as the template for the app.
2. http://ionicframework.com/docs/v2/components/#menus
3. http://ionicframework.com/docs/v2/api/components/menu/Menu/
4. http://ionicframework.com/docs/v2/api/components/nav/NavController/#setRoot
5. http://www.joshmorony.com/ionic-2-first-look-series-your-first-ionic-2-app-explained/
6. 

[Source Code](https://github.com/smukov/AvI/blob/075de809d40259107f6474ee258759d5d5f3ac8b/Ionic/app/app.html)
