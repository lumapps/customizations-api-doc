---
layout: default
title: Session
nav_exclude: true
---

# Session

Part of the JavaScript [API](../api) reference.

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

## session.device

Contains information related to the current device used to display LumApps.

| Option                     | Description                                                              | Option type |
|----------------------------|--------------------------------------------------------------------------|-------------|
| `session.device.isSmall`   | Whether the current device is a small (< 350px) device.                  | `boolean`   |
| `session.device.isMobile`  | Whether the current device is a mobile (>= 350px and < 480px) device.    | `boolean`   |
| `session.device.isDesktop` | Whether the current device is a desktop (>= 1024px and < 1280px) device. | `boolean`   |
| `session.device.isWide`    | Whether the current device is a wide ( >= 1280px) device.                | `boolean`   |

## session.instance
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

## session.isConnected
Boolean that shows whether the current user is connected or not.

## session.language
Id of the language currently used to display the site for the current user.

## session.organization
Contains information related to the current organization (also known as customer).

| Option                                 | Description                                            | Option type |
|----------------------------------------|--------------------------------------------------------|-------------|
| `session.organization.id`              | ID of the current organization.                        | `string`    |
| `session.organization.slug`            | Slug of the current organization.                      | `string`    |
| `session.organization.name`            | Name of the current organization.                      | `string`    |
| `session.organization.enabledFeatures` | List of enabled features for the current organization. | `string[]`  |

## session.user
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

## session.navigations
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
