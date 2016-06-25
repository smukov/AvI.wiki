## Problems

* Textarea won't resize dynamically.
* Spacing between inputs (might be fixable via styling, so maybe don't mention, or try to fix)
* Weird text rendering on Emulator

## References

* https://angular.io/docs/js/latest/guide/forms-deprecated.html#!#sts=Two-way%20data%20binding%20with%20*ngModel

### Inside [(ngModel)]

This section is an optional deep dive into [(ngModel)]. Not interested? Skip ahead!

The punctuation in the binding syntax, [()], is a good clue to what's going on.

In a Property Binding, a value flows from the model to a target property on screen. We identify that target property by surrounding its name in brackets, []. This is a one-way data binding from the model to the view.

In an Event Binding, we flow the value from the target property on screen to the model. We identify that target property by surrounding its name in parentheses, (). This is a one-way data binding in the opposite direction from the view to the model.

No wonder Angular chose to combine the punctuation as [()] to signify a two-way data binding and a flow of data in both directions.

## Commits

* https://github.com/smukov/AvI/commit/66477c0f9a3342f823f70972be56e762b1f7ca52
* https://github.com/smukov/AvI/commit/386f638c57bb7e5fe4adff2d476d11b7b6342c76
* https://github.com/smukov/AvI/commit/022b85ed27885935bf12e4bdd716db77e1de6bd6
* https://github.com/smukov/AvI/commit/39423d6c1dda1a1b5014c1cdb10dc72ebec7d56d
* https://github.com/smukov/AvI/commit/fd4220e1d42dc6aa431f3aefe1f4a446dc484573
* https://github.com/smukov/AvI/commit/c7a5ef6da62b4008e7dee7bd6b7a4d8ab63b144b
* https://github.com/smukov/AvI/commit/5e68521f8a3d7ceda6bcb7904e58643bdf27795d