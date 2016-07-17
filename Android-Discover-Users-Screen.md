# Discover Users Screen

I envisioned my app as a social app that will connect nearby users that have similar interests and goals. To achieve this functionality I need to offer my users a way to discover such users in their vicinity, and send them a *contact request* so they can start communicating. For this I decided to implement a *Discover Users* screen that will show the list of nearby users. The user will be able to swipe through this list and send the contact requests to other users. Let's see how I implemented the UI for this screen.

## Available Resources

Again, Android's maturity is proving to be a great advantage. I managed to find an [official documentation](https://developer.android.com/training/animation/screen-slide.html) that literally hold your hand and guides you through the process of creating an activity with a list of full screen fragments that you can swipe through - exactly what I had in mind.

You can find the original post [here](https://developer.android.com/training/animation/screen-slide.html), but I'm also going to cover some key things that I had to do in order to make it work in my application.

## Create User Details Layout

We need to create a layout that will represent an individual user details. Multiple instances of this layout will be inflated and hosted inside the [`ViewPager`](https://developer.android.com/reference/android/support/v4/view/ViewPager.html). This is a similar approach to creating a layout for individual rows inside a `ListView`.

I won't be pasting here this layout as it's a bit long and at the same time not special in any way. I already created similar layouts in the past in my other posts. Instead, you can follow [this link](https://github.com/smukov/AvI/blob/c279c5f60b69b0402564c87fbe159712e5c3fe89/Android/app/src/main/res/layout/discover_contact_layout.xml) to see the source code.

In addition to this layout I also created another simple layout that will be displayed when there is no more users nearby to send invites to. You can see this layout below:

[Source Code](https://github.com/smukov/AvI/blob/675182c73e4f0656cfaefb60277181cf65945a06/Android/app/src/main/res/layout/no_more_users_discover_layout.xml)
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:textAppearance="?android:attr/textAppearanceMedium"
        android:textSize="18sp"
        android:textStyle="bold"
        android:text="No More Users Nearby"
        android:gravity="center"
        android:paddingBottom="100dp"/>

</LinearLayout>
```

## Create the Fragment

Now, let's create the fragments that will use the layouts that we just defined above. Instances of these fragments will be created and added to `ViewPager` to represent an individual user to which a contact request can be sent. However, let's first define a simple layout for our `No More Users Nearby` message:

[Source Code](https://github.com/smukov/AvI/blob/675182c73e4f0656cfaefb60277181cf65945a06/Android/app/src/main/java/com/thesis/smukov/anative/DiscoverUsers/NoMoreUsersFragment.java)
```java
public class NoMoreUsersFragment extends Fragment {

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        ViewGroup rootView = (ViewGroup) inflater.inflate(
                R.layout.no_more_users_discover_layout, container, false);

        return rootView;
    }
}
```

That was easy. No let's create a fragment class for individual contacts:

[Source Code](https://github.com/smukov/AvI/blob/675182c73e4f0656cfaefb60277181cf65945a06/Android/app/src/main/java/com/thesis/smukov/anative/DiscoverUsers/DiscoverUserFragment.java)
```java
public class DiscoverUserFragment extends Fragment{

    private Contact contact;

    TextView profileName;
    TextView employment;
    TextView education;
    TextView interests;
    TextView knowledgeable;
    TextView currentGoals;


    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        ViewGroup rootView = (ViewGroup) inflater.inflate(
                R.layout.discover_contact_layout, container, false);

        Bundle bundle = getArguments();
        String contactJSON = bundle.getString("contact");
        this.contact = new Gson().fromJson(contactJSON, Contact.class);

        return rootView;
    }

    @Override
    public void onViewCreated(View view, @Nullable Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);

        profileName = (TextView) view.findViewById(R.id.profile_name);
        employment = (TextView) view.findViewById(R.id.txtEmployment);
        education = (TextView) view.findViewById(R.id.txtEducation);
        interests = (TextView) view.findViewById(R.id.txtInterests);
        knowledgeable = (TextView) view.findViewById(R.id.txtKnowledgeable);
        currentGoals = (TextView) view.findViewById(R.id.txtCurrentGoals);

        prepareUI(contact);
    }

    private void prepareUI(Contact contact){
        profileName.setText(contact.getFullName());
        employment.setText(contact.getEmployment());
        education.setText(contact.getEducation());
        interests.setText(contact.getInterests());
        knowledgeable.setText(contact.getKnowledgeableIn());
        currentGoals.setText(contact.getCurrentGoals());
    }

}
```

This one is a bit more complicated, but still very simple to understand. All it does is inflate the `discover_contact_layout` and populates its views with appropriate `Contact` data. 

The `Contact` data is sent to fragment via `setArguments(bundle)` (we'll cover this call a little bit down the road). We are then able to get back this data by calling `getArguments()` method and obtaining the sent `Bundle`. Since contact data is sent in a form of a JSON string, we are using the [Gson](https://github.com/google/gson) library. You can read [here](https://github.com/smukov/AvI/wiki/Android-Add-Library-Dependency) about how I added this library to my Android project.

## Create a Slider Layout

Now let's move to the layout and activity that will host the `ViewPager`.

A [`ViewPager`](https://developer.android.com/reference/android/support/v4/view/ViewPager.html) is a layout manager that allows the user to flip left and right through pages of data. `ViewPager` is most often used in conjunction with `Fragment`, which is a convenient way to supply and manage the lifecycle of each page. There are standard adapters implemented for using fragments with the `ViewPager`, which cover the most common use cases. 



## Create a Slider Activity

## Conclusion

This wasn't a walk in a park really, but it could have been worse. Android's maturity came into play once more, since I found a detailed [documentation](https://developer.android.com/training/animation/screen-slide.html) that guides me through the steps of creating an activity with a list of full screen fragments that you can swipe through. However, I did had some problems to implement a dynamic `ViewPager` from which I can remove pages and slide to next one simultaneously, without leaving garbage.

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-discover-users.png|alt=Discover Users Screen]]

## References

* https://developer.android.com/training/animation/screen-slide.html

## Commits

* [DiscoverUsers page foundation and basic functionality](https://github.com/smukov/AvI/commit/c279c5f60b69b0402564c87fbe159712e5c3fe89)
* [implemented dynamic ViewPager in DiscoverUserPages activity](https://github.com/smukov/AvI/commit/675182c73e4f0656cfaefb60277181cf65945a06)
* [fixed the fab animations](https://github.com/smukov/AvI/commit/de70fe0900450450f8775d15612ded9063123490)