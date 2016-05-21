# Theming

Let's apply a new theme to our application, to make it use similar colors to the ones we used when we changed the theme in [Ionic](/smukov/AvI/wiki/Ionic_Theming).

## Choosing the right colors

I've already covered this topic when I did **Theming for Ionic**, so you can read about this more [here](/smukov/AvI/wiki/Ionic_Theming).

## What is a Theme?

A **theme** is a *style* that is applied to the entire `Activity`, or the entire application. *Styles*, on the other hand, are applied to an individual view. So when you apply a **theme** to your `Activity`, you can make everything within that `Activity` follow the specific set of styles contained within that theme (e.g. - use a specific font for the entire content).

## Creating Custom Themes

To create a set of styles, save an XML file in the **res/values/** directory of your project. The name of the XML file is arbitrary, but it must use the .xml extension and be saved in the **res/values/** folder.

The root node of the XML file must be `<resources>`.

For each style you want to create, add a `<style>` element to the file with a name that uniquely identifies the style. Then add an `<item>` element for each property of that style, with a name that declares the style property and a value to go with it. The value for the `<item>` can be a keyword string, a hex color, a reference to another resource type, or other value depending on the style property. Here's an example file with a single style:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="CodeFont" parent="@android:style/TextAppearance.Medium">
        <item name="android:layout_width">fill_parent</item>
        <item name="android:layout_height">wrap_content</item>
        <item name="android:textColor">#00FF00</item>
        <item name="android:typeface">monospace</item>
    </style>
</resources>
```

This example style can be referenced from an XML layout as `@style/CodeFont`.

The `parent` attribute in the `<style>` element is optional and specifies the resource ID of another style from which this style should inherit properties. You can then override the inherited style properties if you want to. 

To inherit Android Platform's default styles you should use this `parent` attribute like this: `parent="@android:style/TextAppearance"`. However, if you want to inherit from a custom style that you've created yourself, you don't have to use this attribute, instead, you can just prefix the name of the style you want to inherit to the name of your new style, separated by a period, like this: `name="CodeFont.Red"`.

## Editing the Theme

When we generated the Android project using Android Studio, some of the resources, styles and themes were created by default for us. One of these resources is a theme called `AppTheme` that is actually used by default on our app. The settings for this theme are located in **res/values/styles.xml/styles.xml** file, in our Android Project view hierarchy.

If you open the above mentioned file, you'll see that it uses 3 different colors, `colorPrimary`, `colorPrimaryDark`, and `colorAccent`, that are defined in `colors.xml` file. If we open up this file we can change these colors, and create some new ones, to make our Native Android app look similar to our Ionic app. 

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="colorPrimary">#2196F3</color>
    <color name="colorPrimaryDark">#1976D2</color>
    <color name="colorAccent">#FFC107</color><!--colorSecondary in Ionic -->
    <color name="colorLight">#BBDEFB</color>
    <color name="colorTextIcons">#FFFFFF</color>
    <color name="colorPrimaryText">#212121</color>
    <color name="colorSecondaryText">#727272</color>
    <color name="colorDivider">#B6B6B6</color>
    <color name="colorBackground">#FAFAFA</color>

    <color name="colorDanger">#f53d3d</color>
    <color name="colorDark">#222</color>
    <color name="colorFavorite">#69BB7B</color>
</resources>
```

After I defined the new colors, I opened up the `style.xml` file again, and in Theme Editor (more about this below) I applied these colors, so I ended up with the following `style.xml` file:

```xml
<resources>

    <!-- Base application theme. -->
    <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <!-- Customize your theme here. -->
        <item name="colorPrimary">@color/colorPrimary</item>
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
        <item name="colorAccent">@color/colorAccent</item>
        <item name="android:colorBackground">@color/colorBackground</item>
        <item name="android:textColorPrimary">@color/colorPrimaryText</item>
        <item name="android:textColorSecondary">@color/colorSecondaryText</item>
        <item name="android:windowBackground">@color/colorBackground</item>
    </style>

    <style name="AppTheme.NoActionBar">
        <item name="windowActionBar">false</item>
        <item name="windowNoTitle">true</item>
    </style>

    <style name="AppTheme.AppBarOverlay" parent="ThemeOverlay.AppCompat.Dark.ActionBar" />

    <style name="AppTheme.PopupOverlay" parent="ThemeOverlay.AppCompat.Light" />

</resources>
```

#### Using Theme Editor

When you open up a `style.xml` in your Android Studio, in the top right corner you'll find an **Open Editor** link. If you click it, the Android Studio will open up a **Theme Editor** where you'll get a preview of the styles you apply to your theme, mainly the colors. 

Here you can easily select some of the available, pre-defined colors, or create new ones within your resources. Below is a screenshot of the **Theme Editor**.

[[https://github.com/smukov/AvI/blob/master/Other/Imgs/android-theme-editor.png|alt=Theme Editor]]

## Applying a Theme to the App

To apply a style definition as a theme, you must apply the style to an `Activity` or application in the Android manifest. When you do so, every `View` within the `Activity` or application will apply each property that it supports, and ignore the ones that it doesn't. To only apply a style to a single `View`, use the `style` attribute on that particular `View`.

## Conclusion



## References

* http://developer.android.com/tools/help/theme-editor.html