# Chat Screen

After we've implemented the [`elastic-textarea`](https://github.com/smukov/AvI/wiki/Ionic-Elastic-Textarea) and [`chat-bubble`](https://github.com/smukov/AvI/wiki/Ionic-Chat-Bubble) components, it's time to use those new components and create our ionic2 Chat page.

## Getting Started

As always, we'll create a **chatPage** directory in our **app/pages** project folder, and we'll create the 3 required files: **chatPage.html**, **chatPage.js**, and **chatPage.scss**.

### View

[Source Code](https://github.com/smukov/AvI/blob/d45845a242b03d16d42d6ae221360a678da184ae/Ionic/app/pages/chatPage/chatPage.html)
```html
<ion-navbar *navbar primary>
  <ion-title>
    {{contactName}}
  </ion-title>
</ion-navbar>

<ion-content #content padding class="chatPage">

  <ion-list no-lines>
    <ion-item *ngFor="let msg of messages" >
      <chat-bubble [message]="msg"></chat-bubble>
    </ion-item>
  </ion-list>

</ion-content>

<ion-footer class="chatPageFooter">
  <ion-toolbar>

    <ion-item>
      <ion-label style="margin:0px;"></ion-label>
      <div item-content style="width:100%;">
        <elastic-textarea #txtChat placeholder="Type to compose" lineHeight="22"></elastic-textarea>
      </div>
    </ion-item>

    <ion-buttons right>
      <button style="min-width:45px;" (click)="sendMessage()">
        <ion-icon name="send"></ion-icon>
      </button>
    </ion-buttons>
  </ion-toolbar>
</ion-footer>
```

### Styling

The **chatPage.scss** is rather simple in this case. You can see it below.

[Source Code](https://github.com/smukov/AvI/blob/741f64e092adf148b511afeb1b64417eed967c5e/Ionic/app/pages/chatPage/chatPage.scss)
```scss
.chatPage {
  ion-label {
      margin: 0px 8px 13px 0;
  }
}

.chatPageFooter {
  .toolbar-background {
    background: map-get($colors, background-color);
  }
}
```

We are just adjusting the `ion-label` margins because `chat-bubbles` are wrapped inside `ion-label` when `ion-item` is rendered.

### Controller

Let's see the code and then we'll cover the interesting bits.

[Source Code](https://github.com/smukov/AvI/blob/d45845a242b03d16d42d6ae221360a678da184ae/Ionic/app/pages/chatPage/chatPage.js)
```javascript
import {Component, ViewChild} from '@angular/core';
import {NavController, NavParams} from 'ionic-angular';

import {ChatBubble} from '../components/chatBubble/chatBubble';
import {ElasticTextarea} from '../components/elasticTextarea';

@Component({
  templateUrl: 'build/pages/chatPage/chatPage.html',
  directives: [ChatBubble, ElasticTextarea],
  queries: {
    txtChat: new ViewChild('txtChat'),
    content: new ViewChild('content')
  }
})
export class ChatPage {
  static get parameters() {
    return [[NavController], [NavParams]];
  }

  constructor(nav, navParams) {
    this.nav = nav;
    this.navParams = navParams;

    this.contactName = this.navParams.get('contactName');

    this.messages = [
      {
        img: 'build/img/hugh.png',
        position: 'left',
        content: 'Hello from the other side.',
        senderName: 'Gregory',
        time: '28-Jun-2016 21:53'
      },
      {
        img: 'build/img/hugh.png',
        position: 'right',
        content: 'Hi! How are?',
        senderName: 'Me',
        time: '28-Jun-2016 21:55'
      },
      {
        img: 'build/img/hugh.png',
        position: 'left',
        content: "This is some really long test that I'm writing here. Let's see how it wraps.",
        senderName: 'Gregory',
        time: '28-Jun-2016 21:57'
      }
    ];
  }

  sendMessage(){
    this.messages.push({
      img: 'build/img/hugh.png',
      position: 'right',
      content: this.txtChat.content,
      senderName: 'Me',
      time: new Date().toLocaleTimeString()
    });

    this.txtChat.clearInput();

    setTimeout(() => {
      this.content.scrollToBottom(300);//300ms animation speed
    });
  }

}
```

We are importing the `NavParameters` 

 

## Page Navigation

Mention how you sent parameters from ContactPage.js

http://ionicframework.com/docs/v2/api/components/nav/Nav/ -> Back Navigation -> Mention how it was automatically added


## Adding the Input area

* http://ionicframework.com/docs/v2/api/components/toolbar/Toolbar/

## References

* http://ionicframework.com/docs/v2/api/components/nav/Nav/
* http://ionicframework.com/docs/v2/api/components/nav/NavController/
* http://ionicframework.com/docs/v2/api/components/toolbar/Toolbar/

## Commits

* https://github.com/smukov/AvI/commit/9eca804c894244f47fe07277586d65f434e4df9e
* https://github.com/smukov/AvI/commit/51a4b482430b3abedf9727aa1f75bc5ad150f557
* https://github.com/smukov/AvI/commit/d3e13781e7eece2343ba54df27da0ec415b984b4
* https://github.com/smukov/AvI/commit/741f64e092adf148b511afeb1b64417eed967c5e
* https://github.com/smukov/AvI/commit/28aea168aa0cec2b15f182ad23726134dc73b84c
* https://github.com/smukov/AvI/commit/d45845a242b03d16d42d6ae221360a678da184ae