# Adding Profile Screen

In this section we'll  add a Profile Screen to our application, and we'll only focus on the layout part, we won't go into implementation of background logic.

## Profile Screen Layout

On my Profile Screen I want to add a picture of the user, his name, occupation, education, interests, what the user is knowledgeable in, and what are his current goals. I want to show the same information both in Profile Screen and in Contact Screen, with only difference that the Contact Screen is not editable, since it's showing information of other users. 

## Implementation

I'm going to use `LinearLayout` with `vertical` orientation to stack all my views within this layout. The process is pretty straightforward, and the code is rather long, so I won't be showing it here, rather, you can follow [this link](https://github.com/smukov/AvI/blob/a8f2bece220b22de29c821a8a73b604253274344/Android/app/src/main/res/layout/profile_layout.xml) to see the full source code.

As I already said, the difference between Profile and Contact screen is only that the Contact screen is not editable, so I'm going to use this to quickly create the Contact Layout as well. Again, I'm not pasting any code, but you can see what I did in [this](https://github.com/smukov/AvI/commit/3cfe03ede1686583e6c6b5784fb11b214039dc39) changeset] or in [this](https://github.com/smukov/AvI/blob/3cfe03ede1686583e6c6b5784fb11b214039dc39/Android/app/src/main/res/layout/contact_layout.xml) layout file. The process of adding another screens is already described [here](https://github.com/smukov/AvI/wiki/Android_Menu-and-Navigation).

## Conclusion

Creating the 

## Commits
* https://github.com/smukov/AvI/commit/a8f2bece220b22de29c821a8a73b604253274344
* https://github.com/smukov/AvI/commit/3cfe03ede1686583e6c6b5784fb11b214039dc39