---
layout: default
title: API
nav_order: 2
has_children: false
parent: JavaScript
grand_parent: Customizations API
---

# API

The main entrypoint of this API is the object ```window.lumapps```. On this object, the following functions are available:
- [customize](./api/customize)
- [setText](#settext)
- [disable](#disable)
- [getCurrentContent](#getcurrentcontent)
- [getInternalUrl](#getinternalurl)
- [displayNotification](#displaynotification)
- [addWidgetFilters](#addwidgetfilters)
- [addSearchFilters](#addsearchfilters)

### session

```js
window.lumapps.customize(({ targets, components, render, placement, constants, session }) => {
    const { Message } = components;
    const { Kind } = constants;

    render({
        placement: placement.ABOVE,
        target: targets.PAGE,
        toRender: Message({
            className: 'general-message',
            kind: Kind.info,
            children: `Welcome ${session.user.firstName}!`,
            hasBackground: true,
        }),
    });
});
```

The `session` object is a key/value object that allows obtaining information from the current user's session. It is useful when the customizations that we are building need to be configured by the context in which they are executed

#### session.device

Contains information related to the current device used to display LumApps.

| Option                     | Description                                                              | Option type |
|----------------------------|--------------------------------------------------------------------------|-------------|
| `session.device.isSmall`   | Whether the current device is a small (< 350px) device.                  | `boolean`   |
| `session.device.isMobile`  | Whether the current device is a mobile (>= 350px and < 480px) device.    | `boolean`   |
| `session.device.isDesktop` | Whether the current device is a desktop (>= 1024px and < 1280px) device. | `boolean`   |
| `session.device.isWide`    | Whether the current device is a wide ( >= 1280px) device.                | `boolean`   |

#### session.instance
Contains information related to the current instance (also known as site).

| Option                                     | Description                                                | Option type                                                                      |
|--------------------------------------------|------------------------------------------------------------|----------------------------------------------------------------------------------|
| `session.instance.id`                      | ID of the current instance.                                | `string`                                                                         |
| `session.instance.slug`                    | Slug of the current instance.                              | `string`                                                                         |
| `session.instance.subtitle`                | Subtitle of the current instance.                          | Key/value object where the key is a language id and the value is the translation |
| `session.instance.title`                   | Title of the current instance.                             | Key/value object where the key is a language id and the value is the translation |
| `session.instance.isDefaultInstance`       | Whether the current instance is the default one.           | `boolean`                                                                        |
| `session.instance.publicContentAuthorized` | Whether the current instance allows public content or not. | `boolean`                                                                        |
| `session.instance.langs`                   | List of the configured languages for the current instance. | `string[]`                                                                       |
| `session.instance.name`                    | Name of the current instance.                              | `boolean`                                                                        |
| `session.instance.logo`                    | Logo of the current instance.                              | `boolean`                                                                        |
| `session.instance.parent`                  | Parent id of the current instance.                         | `boolean`                                                                        |

#### session.isConnected
Boolean that shows whether the current user is connected or not.

#### session.language
Id of the language currently used to display the site for the current user.

#### session.organization
Contains information related to the current organization (also known as customer).

| Option                                 | Description                                            | Option type |
|----------------------------------------|--------------------------------------------------------|-------------|
| `session.organization.id`              | ID of the current organization.                        | `string`    |
| `session.organization.slug`            | Slug of the current organization.                      | `string`    |
| `session.organization.name`            | Name of the current organization.                      | `string`    |
| `session.organization.enabledFeatures` | List of enabled features for the current organization. | `string[]`  |

#### session.user
Contains information related to the current logged in user.

| Option                             | Description                                                              | Option type                                                      |
|------------------------------------|--------------------------------------------------------------------------|------------------------------------------------------------------|
| `session.user.id`                  | ID of the current user.                                                  | `string`                                                         |
| `session.user.firstName`           | First name of the current user.                                          | `string`                                                         |
| `session.user.lastName`            | Last name of the current user.                                           | `string`                                                         |
| `session.user.fullName`            | Full name of the current user.                                           | `string`                                                         |
| `session.user.isAdmin`             | Whether the current user is an admin of the current instance or not.     | `boolean`                                                        |
| `session.user.instancesSuperAdmin` | Instances id where the current user is admin.                            | `string[]`                                                       |
| `session.user.isSuperAdmin`        | Whether the current user is an admin of the current organization or not. | `boolean`                                                        |
| `session.user.lang`                | Default language for the current user.                                   | `string`                                                         |
| `session.user.langs`               | Alternative languages for the current user.                              | `string[]`                                                       |
| `session.user.primaryEmail`        | Primary email of the current user.                                       | `string[]`                                                       |
| `session.user.profilePictureUrl`   | Profile picture URL of the current user.                                 | `string[]`                                                       |
| `session.user.emails`              | Emails associated to the current user.                                   | `Email[]` where Email is `{ address: string; primary: boolean }` |

### session.navigations
Contains two `Promises`, one for the main navigation and another one for the subnavigation, that allow to retrieve the navigation items displayed on the site. These promises are fulfilled once the data is retrieved by the LumApps web application.

| Promise                     | Description                                                   |    Returned type |
|-----------------------------|---------------------------------------------------------------|-------------------|
| `session.navigations.getCurrent` | Retrieves a promise that fulfills with the information needed to render the main navigation of the site. If the main navigation inheritance feature is activated and the site has a parent site, this promise will return the data to render the site's sub navigation. | `NavigationItem[]`  |
| `session.navigations.getParent` | Retrieves a promise that fulfills with the information needed to render the parent navigation of the site. If the main navigation inheritance feature is activated and the site has a parent site, this promise will be defined. If that is not the case, then this promise will be `null` | `NavigationItem[]`  |

`NavigationItem`

| Option                          | Description                                                                                               | Option type              |
|---------------------------------|-----------------------------------------------------------------------------------------------------------|--------------------------|
| `navigationItem.id`        | Navigation item id, which is the ID entered in the administration page.                                   | `string`                 |
| `navigationItem.uid`            | Navigation item UID.                                                                                      | `string`                 |
| `navigationItem.url`            | Navigation item URL, which should be the URL printed on the link for this navigation item.                | `string`                 |
| `navigationItem.title`          | Key/value object where the key is a language id and the value is the title for the item in that language. | `Record<string, string>` |
| `navigationItem.parentInstance` | Id of the parent instance associated to this navigation item.                                             | `string`                 |
| `navigationItem.className`      | Navigation item class, which is the class entered in the administration.                                  | `string`                 |
| `navigationItem.classes`        | Navigation item classes, prefixed with `main-nav__child--${class}`.                                         `string[]`               |
| `navigationItem.hasItems`       | Whether the navigation item has items as children of itself or not.                                       | `boolean`                |
| `navigationItem.isActive`       | Whether one of the navigation item’s children is the current page or not.                                 | `boolean`                |
| `navigationItem.openInNewTab`   | Whether the navigation item should be opened in a new tab or not.                                         | `boolean`                |
| `navigationItem.isCurrentUrl`   | Whether the navigation item is the current URL or not.                                                    | `boolean`                |
| `navigationItem.isVisible`      | Whether the navigation item should be displayed or not.                                                   | `boolean`                |
| `navigationItem.type`           | The type of the current navigation item.                                                                  | `string`                 |
| `navigationItem.items`          | List of navigation items that have the current navigation item as a parent.                               | `NavigationItem[]`       |
| `navigationItem.link`           | Key/value where the key is a language id and the value is the external link for the item in that language. This value is not empty when the navigation item URL points to an external URL, outside of LumApps                                                                                                        | `Record<string, string>` |
| `navigationItem.title`          | Key/value where the key is a language id and the value is the slug for the item in that language. This value contains the text that should be displayed on the navigation item. It takes into consideration the title of the item to display and if there is a specific override for that item's title       | `Record<string, string>` |
| `navigationItem.slug`           | Key/value where the key is a language id and the value is the slug for the item in that language.         | `Record<string, string>` |

### Using the API

The API provides several functions that can be used in order to customize your site.

#### setText
```js
window.lumapps.setText('search-box', {
    en: 'Explore',
    fr: 'Explorer',
    es: 'Explorar'
});
```

`setText` is a function located at the `lumapps` variable that allows to change the text of a specific component. It has two parameters:
- The id of the component that we want to change the text for
- A key/value object where the key is the id of the language and the value is the text to display on the component.

These are the possible components that can be changed:
- `search-box`: will change the placeholder displayed on the Search box component on the top bar.

These are the available languages with their ids:
- de: German
- en: English
- es: Spanish
- fi: Finnish
- fr: French
- hu: Hungarian
- it: Italian
- ja: Japanese
- nl: Dutch
- pl: Polish
- pt_br: Brazilian Portuguese
- pt: Portuguese
- ro: Romanian
- ru: Russian
- th: Thai
- uk: Ukranian
- vi: Vietnamese
- zh_tw: Chinese Traditional
- zh: Chinese Simplified

### disable
```js
window.lumapps.disable('favorites');
```

`disable` is a function located at the `lumapps` variable that allows to disable specific features of LumApps's UI. This is extremely useful in order to avoid certain components to retrieve unnecessary information that we do not want to display on the site. It only accepts one parameter and that is the id of the component to disable.

These are the ids of the components that can be customized:
- [Favorites](./capabilities#favorites)
- [Navigation](./capabilities#navigation)
- [Navigation UI](./capabilities#navigation)
- [Sub navigation](./capabilities#navigation)
- [Sub navigation UI](./capabilities#navigation)
- [Search box](./capabilities#search-box)
- [Bookmarks](./capabilities#bookmarks)
- [Contribution button](./capabilities#contribution-button)
- [Ask AI search banner](./capabilities#ask-ai-search-banner)

### getCurrentContent

```js
window.lumapps.getCurrentContent();
```

`getCurrentContent`: Function that returns the current content displayed on the page. Since this content changes between pages, this is not a variable but rather a function. Upon executing this function (`const content = window.lumapps.getCurrentContent()`), we will retrieve the following information of the current content:

| Option              | Description                                           | Option type                                                                                               |
|---------------------|-------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| `id`                | Id of the current content.                            | `string`                                                                                                  |
| `slug`              | Slug of the current content.                          | key/value object where the key is a language id and the value is the slug of the content in that language |
| `title`             | Title of the current content.                         | key/value object where the key is a language id and the value is the slug of the content in that language |
| `author`            | Email of the current content's author.                | `string`                                                                                                  |
| `authorId`          | Id of the current content's author.                   | `string`                                                                                                  |
| `canEdit`           | Whether the current user can edit the content or not. | `string`                                                                                                  |
| `customContentType` | Id of the current content's type.                     | `string`                                                                                                  |
| `type`              | Type of content.                                      | `page` or `community`                                                                                     |
| `isHomePage`        | Whether the current content is the home page or not.  | `boolean`                                                                                                 |
| `loadedWidgets`     | List of widgets currently loaded on the page, grouped by their id  | `Record<string, object[]>`                                                                   |

These are the current options that we support and maintain. Any other properties that might be returned when executing `window.lumapps.getCurrentContent()` are not guaranteed to be there in future releases of this API nor do we guarantee that they return stable values between navigations and pages.

### getInternalUrl

```js
window.lumapps.getInternalUrl();
```

`getInternalUrl`: Function that returns the relative LumApps URL for a given slug. For example, if you want to create a link that points towards a content that has the slug `/content`, creating an `a` with `href="/content"` won't work, since LumApps URLs have several other slugs and prefixes in place. In order to obtain the relative LumApps URL, you need to execute the following code:

```js
const url = window.lumapps.getInternalUrl('/content');
```

### displayNotification

Allows displaying a notification at the bottom right hand side of the page. This notification will be displayed for 6 seconds and then it will be automatically hidden. It currently accepts two parameters:
- `kind`: the [kind](./api/constants#kind) of message displayed
- `message`: the message to be displayed on the notification. This can be combined with `session.language` in order to display a different message in different languages.

```js
window.lumapps.customize(({ session, constants }) => {
    const { language } = session;
    const { Kind } = constants;

    const message = {
        en: 'Success!',
        es: 'Éxito!',
    };

    window.lumapps.displayNotification(Kind.success, message[language]);
});
```

### addWidgetFilters

The `addWidgetFilters` function allows you to add custom filters to widgets on your site. This function is available in two locations with different capabilities:

#### Top-level function (Legacy)

```js
window.lumapps.addWidgetFilters(filterConfig);
```

**Important:** The top-level `window.lumapps.addWidgetFilters()` function **does not support public site customizations**. Filters added using this method will only work for authenticated users.

#### Within customize callback (Recommended)

```js
window.lumapps.customize(({ addWidgetFilters }) => {
    addWidgetFilters(filterConfig);
}, { shouldRenderOnPublicSites: true });
```

**Important:** When using `addWidgetFilters` within the `window.lumapps.customize` callback, the function **supports public site customizations** when the `shouldRenderOnPublicSites` configuration option is set to `true`. This allows widget filters to work for both authenticated and anonymous users on public sites.

**Recommendation:** Use the `addWidgetFilters` function within the `customize` callback to ensure compatibility with public site customizations and future updates.

```js
// Example: Adding widget filters with public site support
window.lumapps.customize(({ addWidgetFilters }) => {
    addWidgetFilters({
        // Your filter configuration here
    });
}, { shouldRenderOnPublicSites: true });
```

See the [Public Site Customizations Security](./api/customize#public-site-customizations-security) section for more information about enabling and using public site customizations safely.

### addSearchFilters

The `addSearchFilters` function allows you to add custom filters to global search and Ask AI features on your site. This function is available in two locations with different capabilities:

#### Top-level function (Legacy)

```js
window.lumapps.addSearchFilters(filterConfig);
```

**Important:** The top-level `window.lumapps.addSearchFilters()` function **does not support public site customizations**. Filters added using this method will only work for authenticated users.

#### Within customize callback (Recommended)

```js
window.lumapps.customize(({ addSearchFilters }) => {
    addSearchFilters(filterConfig);
}, { shouldRenderOnPublicSites: true });
```

**Important:** When using `addSearchFilters` within the `window.lumapps.customize` callback, the function **supports public site customizations** when the `shouldRenderOnPublicSites` configuration option is set to `true`. This allows search filters to work for both authenticated and anonymous users on public sites.

**Recommendation:** Use the `addSearchFilters` function within the `customize` callback to ensure compatibility with public site customizations and future updates.

```js
// Example: Adding search filters with public site support
window.lumapps.customize(({ addSearchFilters }) => {
    addSearchFilters({
        metadataIds: ['your-metadata-id'],
    });
}, { shouldRenderOnPublicSites: true });
```

`filterConfig` options:

| Option        | Description                                                                  | Is required? | Option type | Default Value |
|---------------|------------------------------------------------------------------------------|--------------|-------------|---------------|
| `metadataIds` | List of metadata IDs to filter search results and Ask AI by.                 | No           | `string[]`  | `undefined`   |

**Use cases:**
- Filter search results based on custom metadata or business logic
- Apply contextual filters to Ask AI queries based on user attributes or session data
- Restrict search results to specific content types, communities, or categories
- Add dynamic filters based on user permissions or roles

See the [Public Site Customizations Security](./api/customize#public-site-customizations-security) section for more information about enabling and using public site customizations safely.

### CSS classes

Our Design System provides a set of classes that can be reused in order to style our components while maintaining a visual coherence with the rest of the site. These classes can be passed in when using the `className` option for each component, or when you are using the `RawHTML` component. These CSS classes need no custom CSS, they are available out-of-the-box. If you want to implement custom CSS, please take a look at that documentation [here](../css/README.md)

#### Spacing

Use spacing utility classes to add margins or paddings to elements.

- Our spacing base unit metric is `8`.
- Classes are prefixed by `lumx-spacing-margin` for margin and `lumx-spacing-padding` for paddings.
- The directions available for the spacing classes are `top`, `right`, `bottom`, and `left`.
- You can use the `vertical` shortcut for both `top` and `bottom`, `horizontal` for both `right` and `left`, and nothing for all sides.
- Use the `tiny` through `huge` scale to choose the size needed.
- You can also use `none` as the size on any of the directions to enforce zero margin.

For example, this component has margins on the left (16px), top and bottom (8px) sides, but nothing to the right:

![image](./assets/css-classes-margins.png)

The CSS classes used for this are `lumx-spacing-margin-vertical-big` (which provides 8px of margin to top and bottom) and `lumx-spacing-margin-left-huge` (which provides 18px of margin to the left)

The same thing can be done to specify a padding for a component. For example, this component adds a padding of 24px to the component.

![image](./assets/css-classes-padding.png)

The CSS class used for this is `lumx-spacing-padding-huge`.

Sizes range from `tiny` to `huge`, where `tiny` is `4px`, `regular` is `8px`, `big` is `16px` and `huge` is `24px`.

#### Typography

There are also several CSS classes that can be used to specify the size of the text to be displayed.

![image](./assets/css-classes-typography.png)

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

#### Maximum width

LumApps web application has a maximum width for the components displayed, which can be noticed on the top bar components such as the navigation. In order to reuse this logic, you can use the css class `customizations-wrapper` in your components, which will then force the width of your customization to the exact same width as the other components of the site, while considering the application's look and feel on smaller devices.

Without the class `customizations-wrapper`:

![image](./assets/without-customizations-wrapper-class.png)

With the class `customizations-wrapper`:

![image](./assets/with-customizations-wrapper-class.png)


### Using icons

There are several components that have an option to configure a specific icon. On LumApps we use Material Design icons as the icons for our platform. The different icons that are available is quite extensive (around 4000+) and you can find icons and their IDs on the [Material Design site](https://materialdesignicons.com/).

Those icons are not provided to you by LumApps, but directly by the owner(s) of the Pictogrammer website, under the licences available at  https://pictogrammers.com/docs/general/license/. 

In order to retrieve the ID to be used on your customizations, you can go to the Material design site, click an icon and take a look at the details of the icon. A modal window will be displayed:

![image](./assets/material-design-modal.png)

The ID is the modal's title. In the example, it is `ab-testing`.
```html
<Icon icon="ab-testing" />
```
