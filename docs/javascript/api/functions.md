---
layout: default
title: Functions
nav_exclude: true
---

# Functions

Part of the JavaScript [API](../api) reference.

The API provides several functions that can be used in order to customize your site.

## setText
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

## disable
```js
window.lumapps.disable('favorites');
```

`disable` is a function located at the `lumapps` variable that allows to disable specific features of LumApps's UI. This is extremely useful in order to avoid certain components to retrieve unnecessary information that we do not want to display on the site. It only accepts one parameter and that is the id of the component to disable.

These are the ids of the components that can be customized:
- [Favorites](../capabilities#favorites)
- [Navigation](../capabilities#navigation)
- [Navigation UI](../capabilities#navigation)
- [Sub navigation](../capabilities#navigation)
- [Sub navigation UI](../capabilities#navigation)
- [Search box](../capabilities#search-box)
- [Bookmarks](../capabilities#bookmarks)
- [Contribution button](../capabilities#contribution-button)
- [Ask AI search banner](../capabilities#ask-ai-search-banner)

## getCurrentContent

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

## getInternalUrl

```js
window.lumapps.getInternalUrl();
```

`getInternalUrl`: Function that returns the relative LumApps URL for a given slug. For example, if you want to create a link that points towards a content that has the slug `/content`, creating an `a` with `href="/content"` won't work, since LumApps URLs have several other slugs and prefixes in place. In order to obtain the relative LumApps URL, you need to execute the following code:

```js
const url = window.lumapps.getInternalUrl('/content');
```

## displayNotification

Allows displaying a notification at the bottom right hand side of the page. This notification will be displayed for 6 seconds and then it will be automatically hidden. It currently accepts two parameters:
- `kind`: the [kind](./constants#kind) of message displayed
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

## addWidgetFilters

The `addWidgetFilters` function allows you to add custom filters to widgets on your site. This function is available in two locations with different capabilities:

### Top-level function (Legacy)

```js
window.lumapps.addWidgetFilters(filterConfig);
```

**Important:** The top-level `window.lumapps.addWidgetFilters()` function **does not support public site customizations**. Filters added using this method will only work for authenticated users.

### Within customize callback (Recommended)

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

See the [Public Site Customizations Security](./customize#public-site-customizations-security) section for more information about enabling and using public site customizations safely.

## addSearchFilters

The `addSearchFilters` function allows you to add custom filters to global search and Ask AI features on your site. This function is available in two locations with different capabilities:

### Top-level function (Legacy)

```js
window.lumapps.addSearchFilters(filterConfig);
```

**Important:** The top-level `window.lumapps.addSearchFilters()` function **does not support public site customizations**. Filters added using this method will only work for authenticated users.

### Within customize callback (Recommended)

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

See the [Public Site Customizations Security](./customize#public-site-customizations-security) section for more information about enabling and using public site customizations safely.
