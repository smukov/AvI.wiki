# Elastic Textarea

[Source Code](https://github.com/smukov/AvI/blob/d45845a242b03d16d42d6ae221360a678da184ae/Ionic/app/pages/components/elasticTextarea.js)
```javascript
import {Component, ViewChild} from '@angular/core';

@Component({
  selector: 'elastic-textarea',
  inputs: ['placeholder', 'lineHeight', 'content'],
  template:
  `
  <ion-textarea #ionTxtArea
    placeholder='{{placeholder}}'
    [(ngModel)]="content"
    (ngModelChange)='onChange($event)'></ion-textarea>
  `,
  queries: {
    ionTxtArea: new ViewChild('ionTxtArea')
  }
})
export class ElasticTextarea {
  constructor() {
    this.content = "";
    this.lineHeight = "22px";
  }

  ngAfterViewInit(){
    this.txtArea = this.ionTxtArea._elementRef.nativeElement.children[0];
    this.txtArea.style.height = this.lineHeight + "px";
  }

  onChange(newValue){
    this.txtArea.style.height = this.lineHeight + "px";
    this.txtArea.style.height =  this.txtArea.scrollHeight + "px";
  }

  clearInput(){
    this.content = "";
    this.txtArea.style.height = this.lineHeight + "px";
  }
}
```

## @Inputs

Explain also the "msg: message" meaning

## References

* https://www.sitepoint.com/angular-2-components-inputs-outputs/
* https://angular.io/docs/ts/latest/api/core/index/Output-var.html
* https://angular.io/docs/ts/latest/api/core/index/Input-var.html

## Commits

* https://github.com/smukov/AvI/commit/3da81aab07c123efa1709bf5c156fc349e1a820c
* https://github.com/smukov/AvI/commit/28aea168aa0cec2b15f182ad23726134dc73b84c
* https://github.com/smukov/AvI/commit/d45845a242b03d16d42d6ae221360a678da184ae