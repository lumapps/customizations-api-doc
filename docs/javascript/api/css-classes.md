---
layout: default
title: CSS classes
nav_exclude: true
---

# CSS classes

Part of the JavaScript [API](../api) reference.

Our Design System provides a set of classes that can be reused in order to style our components while maintaining a visual coherence with the rest of the site. These classes can be passed in when using the `className` option for each component, or when you are using the `RawHTML` component. These CSS classes need no custom CSS, they are available out-of-the-box. If you want to implement custom CSS, please take a look at that documentation [here](../css/README.md)

## Spacing

Use spacing utility classes to add margins or paddings to elements.

- Our spacing base unit metric is `8`.
- Classes are prefixed by `lumx-spacing-margin` for margin and `lumx-spacing-padding` for paddings.
- The directions available for the spacing classes are `top`, `right`, `bottom`, and `left`.
- You can use the `vertical` shortcut for both `top` and `bottom`, `horizontal` for both `right` and `left`, and nothing for all sides.
- Use the `tiny` through `huge` scale to choose the size needed.
- You can also use `none` as the size on any of the directions to enforce zero margin.

For example, this component has margins on the left (16px), top and bottom (8px) sides, but nothing to the right:

![image](../assets/css-classes-margins.png)

The CSS classes used for this are `lumx-spacing-margin-vertical-big` (which provides 8px of margin to top and bottom) and `lumx-spacing-margin-left-huge` (which provides 18px of margin to the left)

The same thing can be done to specify a padding for a component. For example, this component adds a padding of 24px to the component.

![image](../assets/css-classes-padding.png)

The CSS class used for this is `lumx-spacing-padding-huge`.

Sizes range from `tiny` to `huge`, where `tiny` is `4px`, `regular` is `8px`, `big` is `16px` and `huge` is `24px`.

## Typography

There are also several CSS classes that can be used to specify the size of the text to be displayed.

![image](../assets/css-classes-typography.png)

```html
<p class="lumx-typography-display1">Display 1</p>
<p class="lumx-typography-headline">Headline</p>
<p class="lumx-typography-title">Title</p>
<p class="lumx-typography-subtitle2">Subtitle 2</p>
<p class="lumx-typography-subtitle1">Subtitle 1</p>
<p class="lumx-typography-body2">Body 2</p>
<p class="lumx-typography-body1">Body 1</p>
<p class="lumx-typography-caption">Caption</p>
<p class="lumx-typography-overline">Overline</p>
```

## Maximum width

LumApps web application has a maximum width for the components displayed, which can be noticed on the top bar components such as the navigation. In order to reuse this logic, you can use the css class `customizations-wrapper` in your components, which will then force the width of your customization to the exact same width as the other components of the site, while considering the application's look and feel on smaller devices.

Without the class `customizations-wrapper`:

![image](../assets/without-customizations-wrapper-class.png)

With the class `customizations-wrapper`:

![image](../assets/with-customizations-wrapper-class.png)
