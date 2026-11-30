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
- [customize](#customize)
- [setText](#settext)
- [disable](#disable)
- [getCurrentContent](#getcurrentcontent)
- [getInternalUrl](#getinternalurl)
- [displayNotification](#displaynotification)
- [addWidgetFilters](#addwidgetfilters)
- [addSearchFilters](#addsearchfilters)

## customize

```js
window.lumapps.customize(callback, configuration)
```

Where `callback` is a function that will receive a set of `parameters` and returns `void`. These are the `parameters` that the `callback` function expects:

| Parameter          | Description                                                                                                                                                        |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `targets`          | The different [targets](#targets) that can be customized on your site.                                                                                             |
| `placement`        | The different [placements](#placements) that can be used for positioning components on your site.                                                                  |
| `components`       | A group of [components](#components) that can be used for customizing your site.                                                                                   |
| `constants`        | A group of variables that hold the different [constants](#constants) that can be used for creating components on your site.                                        |
| `render`           | Function that allows rendering a component in a specific placement and target. See more details for this function [here](#render).                                 |
| `session`          | Object that contains several values from the current session that can be useful when creating customizatio ns. See more details for this function [here](#session) |
| `on`               | Function that will be executed upon user actions or component rendering. See more details for this function [here](#on)                                            |
| `pushEvent`        | Function that generates custom events. See more details for this function [here](#pushEvent)                                                                       |
| `getLatestEvents`  | Function that retrieves the latest events generated on the application. See more details for this function [here](#getLatestEvents)                                |
| `state`            | Object that provides state management capabilities. See more details for this function [here](#state)                                                              |
| `addWidgetFilters` | Function that allows adding custom filters to widgets. Supports public site customizations when configured. See more details [here](#addwidgetfilters)              |
| `addSearchFilters` | Function that allows adding custom filters to global search and Ask AI. Supports public site customizations when configured. See more details [here](#addsearchfilters) |
| `onNavigation` (**deprecated**) | Function that will be executed once any widget in a content is rendered. See more details for this function [here](#on-widget-rendered)               |
| `onWidgetRendered` (**deprecated**) | Function that will be executed once the application has performed a navigation. See more details for this function [here](#on-navigation)         |
| `api`          | [Axios](https://github.com/axios/axios) instance that allows the developer to execute AJAX requests. See more details for this function [here](#axios-api)             |

And `configuration` is an object that allows these properties:

| Parameter                  |  Description  |
| -------------------------- | ------------- |
| `shouldRenderOnNavigation` | Whether the customization callback should be executed upon navigation. If `true`, the `callback` will be executed on every navigation that the application executes. **IMPORTANT:** Please make sure that this option applies and is needed to your use case in order to avoid having an unnecessary performance impact. Normally you would not need to set it to true |
| `shouldRenderOnPublicSites` | Whether the customization should be executed for anonymous (unauthenticated) users on public sites. Default is `false`. When set to `true`, the customization will run for both authenticated and unauthenticated users, provided that: 1) The `public-js-customizations` feature flag is enabled for your organization, and 2) The organization setting "Allow anonymous execution of customizations" is enabled in the Back Office Advanced Settings. **IMPORTANT:** This feature is optional and should be used carefully. Refer to the [security considerations](#public-site-customizations-security) section before enabling. |
| `shouldUseCurrentContent`  | If the customization uses data from the current content (by executing `window.lumapps.getCurrentContent()`). As of right now, other than that use case, `shouldUseCurrentContent` should always be `false`. |

### Public Site Customizations Security

When using `shouldRenderOnPublicSites: true`, customizations will execute for anonymous (unauthenticated) users on public sites. This feature requires careful consideration:

**Requirements:**
- Ask your LumApps representative to enable the  `Allow anonymous execution of customizations` Feature Flag for your organization
- The organization setting "Allow anonymous execution of customizations" must be enabled in Back Office > Advanced Settings > Customization

**Important Security Considerations:**

⚠️ **Warning:** This feature is optional and you are not required to activate it. Its use is entirely at your own risk. The use of this feature may cause the Application to behave erratically and pose security risks. We strongly recommend that you contact your IT and security departments before activating it. LumApps maintains no oversight or control over this feature's application.

**Best Practices:**
- Only enable public site customizations if absolutely necessary for your use case
- Carefully review all customization code that will run on public sites
- Avoid exposing sensitive information in customizations visible to anonymous users
- Test thoroughly on public pages before deploying to production
- Consider the performance impact of customizations on public pages
- Regularly audit your public customizations for security vulnerabilities

**Example Usage:**

```js
// Customization that only runs for authenticated users (default behavior)
window.lumapps.customize(({ render, targets, placement, components }) => {
    render(targets.HEADER, placement.AFTER, components.Banner({
        text: 'Welcome back!',
    }));
});

// Customization that runs for both authenticated and anonymous users
window.lumapps.customize(({ render, targets, placement, components }) => {
    render(targets.HEADER, placement.AFTER, components.Banner({
        text: 'Welcome to our public site!',
    }));
}, { shouldRenderOnPublicSites: true });
```

### events

`events` is a key/value object that holds the available events that can be subcribed to on LumApps. This variable allows developers to avoid figuring out which ids to use in order to listen to a specific event, and it also defines the available events that can be used for customization. As of now, these are the values for this object:

| Target                           | Description                                                                         | Compatibilities                                        |
|----------------------------------|-------------------------------------------------------------------------------------|--------------------------------------------------------|
| `events.NAVIGATION`              | Event id for user navigation events.                                                | [Documentation](#event-navigation)                     |
| `events.SEARCH`                  | Event id for the user search page interaction events.                               | [Documentation](#event-search)                         |
| `events.WIDGET_RENDERED`         | Event id for the event triggered after rendering a widget.                          | [Documentation](#event-widget-rendered)                |

### targets

`targets` is a key/value object that holds the available targets that can be customized on LumApps. This variable allows developers to avoid figuring out which ids to use in order to customize a specific target, and it also defines the available targets that can be customized. As of now, these are the values for this object:

#### Specific components
The following table displays the targets for the individual components across LumApps

| Target                               | Description                                                                         | Compatibilities                                             |
|--------------------------------------|-------------------------------------------------------------------------------------|-------------------------------------------------------------|
| `targets.APP`                        | Target id for application                                                           | [Documentation](./capabilities#application)                 |
| `targets.ASK_AI_SEARCH_BANNER`       | Target id for the Ask AI search banner displayed on the search page.                | [Documentation](./capabilities#ask-ai-search-banner)        |
| `targets.ASK_AI_SEARCH_BANNER_RESULTS` | Target id for the Ask AI answer displayed on the search page.                     | [Documentation](./capabilities#ask-ai-search-banner-results) |
| `targets.BOOKMARKS`                  | Target id for the bookmarks/app launcher component                                  | [Documentation](./capabilities#bookmarks)                   |
| `targets.BOOKMARKS_ITEMS`            | Target id for the bookmarks displayed inside the app launcher                       | [Documentation](./capabilities#bookmarks-items)             |
| `targets.CONTRIBUTION_BUTTON`        | Target id for the contribution button.                                              | [Documentation](./capabilities#contribution-button)         |
| `targets.CONTRIBUTION_MENU`          | Target id for the contribution menu.                                                | [Documentation](./capabilities#contribution-menu)           |
| `targets.CONTEXTUAL_ACTIONS`         | Target id for the contextual actions menu on the right hand side of a content page. | [Documentation](./capabilities#contextual-actions)          |
| `targets.FAVORITES`                  | Target id for the favorite directories.                                             | [Documentation](./capabilities#favorites)                   |
| `targets.HEADER`                     | Target id for the site's header.                                                    | [Documentation](./capabilities#header)                      |
| `targets.LOGO`                       | Target id for the site's logo.                                                      | [Documentation](./capabilities#logo)                        |
| `targets.NAVIGATION`                 | Target id for the main navigation.                                                  | [Documentation](./capabilities#navigation)                  |
| `targets.NAVIGATION_UI`              | Target id for the main navigation's UI.                                             | [Documentation](./capabilities#navigation)                  |
| `targets.NOTIFICATIONS_BUTTON`       | Target id for the notifications center component.                                   | [Documentation](./capabilities#header)                      |
| `targets.SEARCH_BOX`                 | Target id for the search box.                                                       | [Documentation](./capabilities#search-box)                  |
| `targets.SEARCH_CUSTOM_METADATA`     | Target id for search custom metadata.                                               | [Documentation](./capabilities#search-custom-metadata)      |
| `targets.SEARCH_EXTENSION_RESULT`    | Target id for result coming from search extensions. For further information, please refer to the [search SDK documentation](https://docs.lumapps.com/docs/ls/content/7922416882680847/docs/devportal-devportal-landing/devportal-l7646654821110653/devportal-l18963592772091442/devportal-l2842548453481841/devportal-l5187611046361645). | [Documentation](./capabilities#search-extension-result)      |
| `targets.SEARCH_RESULT_ICON`         | Target id for icons of the search result page and quick search.                     | [Documentation](./capabilities#search-result-icon)          |
| `targets.SEARCH_TAB`                 | Target id for search tab.                                                           | [Documentation](./capabilities#search-tab)                  |
| `targets.SETTINGS`                   | Target id for the settings menu.                                                    | [Documentation](./capabilities#settings)                    |
| `targets.SETTINGS_BUTTON`            | Target id for the settings icon on the top bar.                                     | [Documentation](./capabilities#settings-button)             |
| `targets.STICKY_HEADER`              | Target id for the sticky header.                                                    | [Documentation](./capabilities#sticky-header)               |
| `targets.SUB_NAVIGATION`             | Target id for the sub navigation.                                                   | [Documentation](./capabilities#sub-navigation)              |
| `targets.SUB_NAVIGATION_UI`          | Target id for the sub navigation's UI.                                              | [Documentation](./capabilities#sub-navigation-ui)           |
| `targets.USER_CARD_FIELDS`           | Target id for the user card displayed on hovering users                             | [Documentation](./capabilities#user-card-fields)            |
| `targets.USER_DROPDOWN_LINKS`        | Target id for the user dropdown links page.                                         | [Documentation](./capabilities#user-dropdown-links)         |
| `targets.USER_PROFILE_HEADER_FIELDS` | Target id for the user profile header fields                                        | [Documentation](./capabilities#user-profile-header-fields)  |
| `targets.USER_PROFILE_ORG_CHART`     | Target id for the user profile organization chart                                   | [Documentation](./capabilities#organization-chart)          |
| `targets.WIDGET`                     | Target id for a widget.                                                             | [Documentation](./capabilities#widget)                      |

#### Pages
The following table displays the targets for LumApps pages
| Target                               | Description                                                                         | Compatibilities                                             |
|--------------------------------------|-------------------------------------------------------------------------------------|-------------------------------------------------------------|
| `targets.COMMUNITY`                  | Target id for the community pages                                                   | [Documentation](./capabilities#community)                   |
| `targets.CONTENT`                    | Target id for the content page                                                      | [Documentation](./capabilities#content)                     |
| `targets.CUSTOM_LIST`                | Target id for the custom list page.                                                 | [Documentation](./capabilities#custom-list)                 |
| `targets.DIRECTORY`                  | Target id for the directory.                                                        | [Documentation](./capabilities#directory)                   |
| `targets.ERROR_PAGE`                 | Target id for the error pages.                                                      | [Documentation](./capabilities#error-page)                  |
| `targets.FEED`                       | Target id for the feed page.                                                        | [Documentation](./capabilities#feed)                        |
| `targets.NOT_FOUND_PAGE`             | Target id for the not found error page (error code 404).                            | [Documentation](./capabilities#not-found-page)              |
| `targets.PAGE`                       | Target id for all pages.                                                            | [Documentation](./capabilities#page)                        |
| `targets.PLAYLIST`                   | Target id for the playlist page.                                                    | [Documentation](./capabilities#playlist)                    |
| `targets.PROFILE`                    | Target id for the profile page.                                                     | [Documentation](./capabilities#profile)                     |
| `targets.SEARCH`                     | Target id for the search page.                                                      | [Documentation](./capabilities#search)                      |
| `targets.SPACE`                      | Target id for the space page.                                                       | [Documentation](./capabilities#space)                       |
| `targets.USER_DIRECTORY`             | Target id for the user directory.                                                   | [Documentation](./capabilities#user-directory)              |
| `targets.USER_SETTINGS`              | Target id for the user settings page.                                               | [Documentation](./capabilities#user-settings)               |
| `targets.VIDEO`                      | Target id for the video page.                                                       | [Documentation](./capabilities#video)                       |

#### widget target

The Widget target needs to be used in combination with a widget id. The final target passed in into the `render` function should be `${targets.WIDGET}-${widget-id}`.

```js
window.lumapps.customize(({ targets, components, render, placement, constants }) => {
    const { Message } = components;
    const { Kind } = constants;

    render({
        placement: placement.ABOVE,
        target: 'widget-2452456502u0596839-468345',
        toRender: Message({
            className: 'widget-message',
            kind: Kind.info,
            children: 'Message above the widget 5251881089236992',
            hasBackground: true,
        }),
    });
});
```

You can also use the `identifier` that can be added into the Style configuration on your widget while editing a content as a target for rendering customizations. The final target passed in into the `render` function should be `${targets.WIDGET}-${identifier}`.

![Widget identifier](./assets/widget-identifier.png "Widget identifier")

```js
window.lumapps.customize(({ targets, components, render, placement, constants }) => {
    const { Message } = components;
    const { Kind } = constants;

    render({
        placement: placement.ABOVE,
        target: 'widget-estimate-reading-time',
        toRender: Message({
            className: 'widget-message',
            kind: Kind.info,
            children: 'Message above the widget estimate-reading-time',
            hasBackground: true,
        }),
    });
});
```

### placements

`placement` is a key/value object that holds the available placements that can be used for customizing LumApps.

This variable allows developers to avoid figuring out which ids to use in order to customize a specific target, and it also defines the available palcements that can be customized. As of now, these are the values for this object:

| Placement           | Description                                                  |
|---------------------|--------------------------------------------------------------|
| `placement.ABOVE`   | Places the customized component at the top of the target.    |
| `placement.UNDER`   | Places the customized component at the bottom of the target. |
| `placement.LEFT`    | Places the customized component at the left of the target.   |
| `placement.RIGHT`   | Places the customized component at the right of the target.  |
| `placement.REPLACE` | Replaces the target for the customized component.            |



**Note:** not all placements are compatible with every single target. Please take a look at this compatibility in the [capabilities](./capabilities.md) documentation.

### constants

#### Alignment

```js
window.lumapps.customize(({ constants }) => {
    const { Alignment } = constants;
});
```

| Option                   | Description                                                                                       |
|--------------------------|---------------------------------------------------------------------------------------------------|
| `Alignment.bottom`       | Aligns items to the bottom of the flexbox container.                                              |
| `Alignment.center`       | Aligns items to the center of the flexbox container.                                              |
| `Alignment.top`          | Aligns items to the top of the flexbox container.                                                 |
| `Alignment.end`          | Aligns items at the end of the flexbox container.                                                 |
| `Alignment.start`        | Aligns items at the start of the flexbox container.                                               |
| `Alignment.spaceBetween` | Distributes items evenly. The first item is flush with the start, the last is flush with the end. |
| `Alignment.spaceAround`  | Distributes items evenly. Items have a half-size space on either end.                             |

#### ColorPalette

```js
window.lumapps.customize(({ constants }) => {
    const { ColorPalette } = constants;
});
```

`ColorPalette` is a key/value object that provides the possible colors for a component.

| Option                   | Description                                                                                                            | Color                               |
|--------------------------|------------------------------------------------------------------------------------------------------------------------|-------------------------------------|
| `ColorPalette.primary`   | Will use the primary color that has been set for your site.                                                            |                                     |
| `ColorPalette.secondary` | Will use the secondary color that has been set for your site.                                                          |                                     |
| `ColorPalette.dark`      | Will use the dark theme as the color the component. This is the default value for all components.                      | ![image](./assets/color-dark.png)   |
| `ColorPalette.light`     | Will use the light theme as the color of the component. Best used when the background container has a very dark color. | ![image](./assets/color-light.png)  |
| `ColorPalette.yellow`    | Will use the yellow LumApps color as the color of the component.                                                       | ![image](./assets/color-yellow.png) |
| `ColorPalette.blue`      | Will use the blue LumApps color as the color of the component.                                                         | ![image](./assets/color-blue.png)   |
| `ColorPalette.red`       | Will use the red LumApps color as the color of the component.                                                          | ![image](./assets/color-red.png)    |
| `ColorPalette.green`     | Will use the green LumApps color as the color of the component.                                                        | ![image](./assets/color-green.png)  |
| `ColorPalette.grey`      | Will use the grey LumApps color as the color of the component.                                                         | ![image](./assets/color-dark.png)   |

#### Emphasis

```js
window.lumapps.customize(({ constants }) => {
    const { Emphasis } = constants;
});
```

`Emphasis` is a key/value object that provides the possible emphasis for a component.

| Option               | Description                                                            | Emphasis                                |
|----------------------|------------------------------------------------------------------------|-----------------------------------------|
| `Emphasis.primary`   | Determines that the button should be displayed with a high emphasis.   | ![image](./assets/emphasis-high.png)    |
| `Emphasis.secondary` | Determines that the button should be displayed with a medium emphasis. | ![image](./assets/emphasis-medium.png)  |
| `Emphasis.dark`      | Determines that the button should be displayed with a low emphasis.    | ![image](./assets/emphasis-low.png)     |

#### Kind

```js
window.lumapps.customize(({ constants }) => {
    const { Kind } = constants;
});
```

`Kind` is a key/value object that provides the possible kinds for a component. Mostly used for the `Message` component.

| Option         | Description                                                            | Kind                                |
|----------------|------------------------------------------------------------------------|-------------------------------------|
| `Kind.info`    | Determines that the message should be displayed with the kind info.    | ![image](./assets/kind-info.png)    |
| `Kind.success` | Determines that the message should be displayed with the kind success. | ![image](./assets/kind-success.png) |
| `Kind.error`   | Determines that the message should be displayed with the kind error.   | ![image](./assets/kind-error.png)   |
| `Kind.warning` | Determines that the message should be displayed with the kind warning. | ![image](./assets/kind-warning.png) |

#### Orientation

```js
window.lumapps.customize(({ constants }) => {
    const { Orientation } = constants;
});
```

`Orientation` is a key/value object that provides the possible orientations for a component. Mostly used for the `FlexBox` component.

| Option                   | Description                                                                                      | Orientation                                   |
|--------------------------|--------------------------------------------------------------------------------------------------|-----------------------------------------------|
| `Orientation.horizontal` | Determines that components on the flexbox will be displayed horizontally one next to each other. | ![image](./assets/orientation-horizontal.png) |
| `Orientation.vertical`   | Determines that components on the flexbox will be displayed vertically one next to each other.   | ![image](./assets/orientation-vertical.png)   |

#### Size

```js
window.lumapps.customize(({ constants }) => {
    const { Size } = constants;
});
```

`Size` is a key/value object that provides the possible sizes for a component.

![image](./assets/size.png)

#### ThumbnailVariant

```js
window.lumapps.customize(({ constants }) => {
    const { ThumbnailVariant } = constants;
});
```

`ThumbnailVariant` is a key/value object that provides the possible variants for a thumbnail

| Option                     | Description                                                   |
|----------------------------|---------------------------------------------------------------|
| `ThumbnailVariant.squared` | Determines that thumbnail is displayed with a square border.  |
| `ThumbnailVariant.rounded` | Determines that thumbnail is displayed with a rounded border. |

![image](./assets/thumbnail-variant.png)

### render

The `render` function allows to display components in a specific placement targetting a specific target. It has two use cases:
- Render components without a context.
- Render component with a context

The `render` function can be executed in order to create components that will be displayed in a given placement and target.

```js
window.lumapps.customize(({ targets, components, render, placement, constants }) => {
    const { Message } = components;
    const { Kind } = constants;

    render({
        placement: placement.ABOVE,
        target: targets.PAGE,
        /**
         * Message has no relation with the context of the page.
         */
        toRender: Message({
            className: 'general-message',
            kind: Kind.info,
            children: 'Message above all pages',
            hasBackground: true,
        }),
    });
});
```

`render` is a function that allows rendering a component in a specific `target` and `placement`. The `render` function accepts an object with the following properties:

| Option      | Description                                                                                  | Is required? | Option type              | Default Value |
|-------------|----------------------------------------------------------------------------------------------|--------------|--------------------------|---------------|
| `placement` | Where the custom component should be rendered at the specific target.                        | Yes          | [Placement](#placement)  | `undefined`   |
| `target`    | What section of the LumApps application is targeted by this customization.                   | Yes          | [Target](#targets)       | `undefined`   |
| `targets`   | What sections of the LumApps application are targeted by this customization.                 | No           | List of [Target](#targets)   | `undefined`   |
| `toRender`  | Single component or list of components that will be rendered at the `target` and `placement`. | Only  if `toRenderWithContext` is `undefined`        | Component or Component[] | `undefined`   |
| `toRenderWithContext`  | Same as `toRender` but expects a function that will receive additional context specific to the given `target`.  | Only if `toRender` is `undefined`          | Function | `undefined`   |

### Context compatible targets
If the target allows it, the `toRenderWithContext` properties allows to render a component using additionnal context.

The `render` function can be executed in order to create components that will be displayed in a given placement and target.

```js
window.lumapps.customize(({ targets, components, render, placement, constants }) => {
    const { Card, Message } = components;
    const { Kind } = constants;

    render({
        placement: placement.ABOVE,
        target: targets.USER_PROFILE_ORG_CHART,
        /**
         * The card can use the displayed user's data.
         */
        toRenderWithContext: (context) => {
            return Card({
                className: 'user-about-page__article',
                children: [
                    Message({
                        kind: Kind.info,
                        children: `Welcome to ${context.user.fullName}'s profile`,
                        hasBackground: true,
                    }),
                ],
            });
        },
    });
});
```

Here are the compatible targets and their received context:

#### [Organization chart context](./capabilities#organization-chart)

#### [Organization chart context](./capabilities#organization-chart)

| Option  | Description                                   | Option type |
|---------|-----------------------------------------------|-------------|
| `user`  | The currently displayed user's data.          | `object`    |

**`user` options:**

| Option             | Description                                                      | Option type |
|--------------------|------------------------------------------------------------------|-------------|
| `id`               | The user's id.                                                   | `string`    |
| `primaryEmail`     | The user's email.                                                | `string`    |
| `profilePictureUrl`| The user's profile picture.                                      | `string`    |
| `firstName`        | The user's first name.                                           | `string`    |
| `lastName`         | The user's last name.                                            | `string`    |
| `fullName`         | The user's full name, formatted using the current user's locale. | `string`    |

#### [Widget](./capabilities#widget)

| Option    | Description                        | Option type |
|-----------|------------------------------------|-------------|
| `widget`  | The currently displayed widget's data. | `object`    |

#### [All page targets](./api.md#pages)

| Option      | Description                         | Option type |
|-------------|-------------------------------------|-------------|
| `id`        | The currently displayed entity id.  | `string`    |
| `type`      | The currently displayed entity type | `string`    |
| `name`      | The currently displayed entity name | `string`    |
| `isLoading` | Whether the page is loading or not  | `boolean`   |
| `isMobile`  | True if the view not desktop.       | `boolean`   |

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
- `kind`: the [kind](#kind) of message displayed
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

See the [Public Site Customizations Security](#public-site-customizations-security) section for more information about enabling and using public site customizations safely.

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

See the [Public Site Customizations Security](#public-site-customizations-security) section for more information about enabling and using public site customizations safely.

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
