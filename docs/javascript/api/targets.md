---
layout: default
title: Targets
nav_exclude: true
---

# Targets

Part of the JavaScript [API](../api) reference.

`targets` is a key/value object that holds the available targets that can be customized on LumApps. This variable allows developers to avoid figuring out which ids to use in order to customize a specific target, and it also defines the available targets that can be customized. As of now, these are the values for this object:

## Specific components
The following table displays the targets for the individual components across LumApps

| Target                               | Description                                                                         | Compatibilities                                             |
|--------------------------------------|-------------------------------------------------------------------------------------|-------------------------------------------------------------|
| `targets.APP`                        | Target id for application                                                           | [Documentation](../capabilities#application)                 |
| `targets.ASK_AI_SEARCH_BANNER`       | Target id for the Ask AI search banner displayed on the search page.                | [Documentation](../capabilities#ask-ai-search-banner)        |
| `targets.ASK_AI_SEARCH_BANNER_RESULTS` | Target id for the Ask AI answer displayed on the search page.                     | [Documentation](../capabilities#ask-ai-search-banner-results) |
| `targets.BOOKMARKS`                  | Target id for the bookmarks/app launcher component                                  | [Documentation](../capabilities#bookmarks)                   |
| `targets.BOOKMARKS_ITEMS`            | Target id for the bookmarks displayed inside the app launcher                       | [Documentation](../capabilities#bookmarks-items)             |
| `targets.CONTRIBUTION_BUTTON`        | Target id for the contribution button.                                              | [Documentation](../capabilities#contribution-button)         |
| `targets.CONTRIBUTION_MENU`          | Target id for the contribution menu.                                                | [Documentation](../capabilities#contribution-menu)           |
| `targets.CONTEXTUAL_ACTIONS`         | Target id for the contextual actions menu on the right hand side of a content page. | [Documentation](../capabilities#contextual-actions)          |
| `targets.FAVORITES`                  | Target id for the favorite directories.                                             | [Documentation](../capabilities#favorites)                   |
| `targets.HEADER`                     | Target id for the site's header.                                                    | [Documentation](../capabilities#header)                      |
| `targets.LOGO`                       | Target id for the site's logo.                                                      | [Documentation](../capabilities#logo)                        |
| `targets.NAVIGATION`                 | Target id for the main navigation.                                                  | [Documentation](../capabilities#navigation)                  |
| `targets.NAVIGATION_UI`              | Target id for the main navigation's UI.                                             | [Documentation](../capabilities#navigation)                  |
| `targets.NOTIFICATIONS_BUTTON`       | Target id for the notifications center component.                                   | [Documentation](../capabilities#header)                      |
| `targets.SEARCH_BOX`                 | Target id for the search box.                                                       | [Documentation](../capabilities#search-box)                  |
| `targets.SEARCH_CUSTOM_METADATA`     | Target id for search custom metadata.                                               | [Documentation](../capabilities#search-custom-metadata)      |
| `targets.SEARCH_EXTENSION_RESULT`    | Target id for result coming from search extensions. For further information, please refer to the [search SDK documentation](https://docs.lumapps.com/docs/ls/content/7922416882680847/docs/devportal-devportal-landing/devportal-l7646654821110653/devportal-l18963592772091442/devportal-l2842548453481841/devportal-l5187611046361645). | [Documentation](../capabilities#search-extension-result)      |
| `targets.SEARCH_RESULT_ICON`         | Target id for icons of the search result page and quick search.                     | [Documentation](../capabilities#search-result-icon)          |
| `targets.SEARCH_TAB`                 | Target id for search tab.                                                           | [Documentation](../capabilities#search-tab)                  |
| `targets.SETTINGS`                   | Target id for the settings menu.                                                    | [Documentation](../capabilities#settings)                    |
| `targets.SETTINGS_BUTTON`            | Target id for the settings icon on the top bar.                                     | [Documentation](../capabilities#settings-button)             |
| `targets.STICKY_HEADER`              | Target id for the sticky header.                                                    | [Documentation](../capabilities#sticky-header)               |
| `targets.SUB_NAVIGATION`             | Target id for the sub navigation.                                                   | [Documentation](../capabilities#sub-navigation)              |
| `targets.SUB_NAVIGATION_UI`          | Target id for the sub navigation's UI.                                              | [Documentation](../capabilities#sub-navigation-ui)           |
| `targets.USER_CARD_FIELDS`           | Target id for the user card displayed on hovering users                             | [Documentation](../capabilities#user-card-fields)            |
| `targets.USER_DROPDOWN_LINKS`        | Target id for the user dropdown links page.                                         | [Documentation](../capabilities#user-dropdown-links)         |
| `targets.USER_PROFILE_HEADER_FIELDS` | Target id for the user profile header fields                                        | [Documentation](../capabilities#user-profile-header-fields)  |
| `targets.USER_PROFILE_ORG_CHART`     | Target id for the user profile organization chart                                   | [Documentation](../capabilities#organization-chart)          |
| `targets.WIDGET`                     | Target id for a widget.                                                             | [Documentation](../capabilities#widget)                      |

## Pages
The following table displays the targets for LumApps pages
| Target                               | Description                                                                         | Compatibilities                                             |
|--------------------------------------|-------------------------------------------------------------------------------------|-------------------------------------------------------------|
| `targets.COMMUNITY`                  | Target id for the community pages                                                   | [Documentation](../capabilities#community)                   |
| `targets.CONTENT`                    | Target id for the content page                                                      | [Documentation](../capabilities#content)                     |
| `targets.CUSTOM_LIST`                | Target id for the custom list page.                                                 | [Documentation](../capabilities#custom-list)                 |
| `targets.DIRECTORY`                  | Target id for the directory.                                                        | [Documentation](../capabilities#directory)                   |
| `targets.ERROR_PAGE`                 | Target id for the error pages.                                                      | [Documentation](../capabilities#error-page)                  |
| `targets.FEED`                       | Target id for the feed page.                                                        | [Documentation](../capabilities#feed)                        |
| `targets.NOT_FOUND_PAGE`             | Target id for the not found error page (error code 404).                            | [Documentation](../capabilities#not-found-page)              |
| `targets.PAGE`                       | Target id for all pages.                                                            | [Documentation](../capabilities#page)                        |
| `targets.PLAYLIST`                   | Target id for the playlist page.                                                    | [Documentation](../capabilities#playlist)                    |
| `targets.PROFILE`                    | Target id for the profile page.                                                     | [Documentation](../capabilities#profile)                     |
| `targets.SEARCH`                     | Target id for the search page.                                                      | [Documentation](../capabilities#search)                      |
| `targets.SPACE`                      | Target id for the space page.                                                       | [Documentation](../capabilities#space)                       |
| `targets.USER_DIRECTORY`             | Target id for the user directory.                                                   | [Documentation](../capabilities#user-directory)              |
| `targets.USER_SETTINGS`              | Target id for the user settings page.                                               | [Documentation](../capabilities#user-settings)               |
| `targets.VIDEO`                      | Target id for the video page.                                                       | [Documentation](../capabilities#video)                       |

## widget target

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

![Widget identifier](../assets/widget-identifier.png "Widget identifier")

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
