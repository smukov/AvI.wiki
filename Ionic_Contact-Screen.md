## Creating Contact Page

In the previous post we created the My Profile page. Now, we'll create another page called Contact, that will have the same layout as My Profile page, but it won't be editable, since it's showing information of other users.

## Implementation

Again, we'll start by creating the **contactPage** folder and adding the required 3 documents.

#### Controller

Controller is almost exact to the one we defined for My Profile page so I won't be pasting code snippets here. You can find the source code for the controller [here](https://github.com/smukov/AvI/blob/fd4220e1d42dc6aa431f3aefe1f4a446dc484573/Ionic/app/pages/contactPage/contactPage.js)

#### View

The view is pretty straightforward as well. The main difference between this view and the one for My Profile page is that this one uses paragraphs `<p>` instead of `input` components. This is because this page doesn't take any input.

[Source Code](https://github.com/smukov/AvI/blob/5e68521f8a3d7ceda6bcb7904e58643bdf27795d/Ionic/app/pages/contactPage/contactPage.html)
```html
<!-- code omitted for brevity -->

<ion-content padding class="contactPage">
  <profile-header #header></profile-header>

  <ion-list no-lines style="margin-top:10px">
    <ion-item>
      <p>{{employment}}</p>
    </ion-item>
    <ion-item>
      <p>{{education}}</p>
    </ion-item>
    <ion-item>
      <p class='section-name'>Interests</p>
      <p>{{interests}}</p>
    </ion-item>
    <ion-item>
      <p class='section-name'>Knowledgeable In</p>
      <p>{{knowledgeable}}</p>
    </ion-item>
    <ion-item>
      <p class='section-name'>Goals</p>
      <p>{{currentGoals}}</p>
    </ion-item>
  </ion-list>
</ion-content>
```

I'm also using the `no-line` attribute on my `ion-list` component, so that no lines are drawn between the list elements.

#### Styling

##### contactPage.scss
[Source Code](https://github.com/smukov/AvI/blob/5e68521f8a3d7ceda6bcb7904e58643bdf27795d/Ionic/app/pages/contactPage/contactPage.scss)
```scss
.contactPage {

  .section-name {
    font-weight: bold;
    font-size: medium;
    color: map-get($colors, secondary-text);
  }

  p {
    font-size: large;
    color: map-get($colors, primary-text);
  }
}
```

This will adjust the font size and the colors of the paragraphs that I'm using within the **contactPage.html** view.

##### app.core.scss
[Source Code](https://github.com/smukov/AvI/blob/5e68521f8a3d7ceda6bcb7904e58643bdf27795d/Ionic/app/theme/app.core.scss)
```scss
p {
  word-wrap: break-word;
  white-space: normal;
}
```

The above style makes the paragraph elements properly wrap the text inside it in multiple lines, and it also breaks the word that is too long to fit the width of the paragraph. I want this to apply to all `<p>` elements inside my application, so that's why I'm defining this style in **app.core.scss**.

## Conclusion

As you've seen, creating the Contact page was pretty straightforward. Below you can see a screenshot of the My Profile page (left), and the Contact page (right).

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/ionic-profile-contact-page-layout.png|alt=Profile and Contact Layout]]

## References

* http://ionicframework.com/docs/v2/components/#list-no-lines

## Commits

* https://github.com/smukov/AvI/commit/fd4220e1d42dc6aa431f3aefe1f4a446dc484573
* https://github.com/smukov/AvI/commit/5e68521f8a3d7ceda6bcb7904e58643bdf27795d

