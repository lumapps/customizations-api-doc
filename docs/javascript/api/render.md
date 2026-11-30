---
layout: default
title: Render
nav_exclude: true
---

# Render

Part of the JavaScript [API](../api) reference.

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
| `placement` | Where the custom component should be rendered at the specific target.                        | Yes          | [Placement](./placements)  | `undefined`   |
| `target`    | What section of the LumApps application is targeted by this customization.                   | Yes          | [Target](./targets)       | `undefined`   |
| `targets`   | What sections of the LumApps application are targeted by this customization.                 | No           | List of [Target](./targets)   | `undefined`   |
| `toRender`  | Single component or list of components that will be rendered at the `target` and `placement`. | Only  if `toRenderWithContext` is `undefined`        | Component or Component[] | `undefined`   |
| `toRenderWithContext`  | Same as `toRender` but expects a function that will receive additional context specific to the given `target`.  | Only if `toRender` is `undefined`          | Function | `undefined`   |

## Context compatible targets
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

### [Organization chart context](../capabilities#organization-chart)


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

### [Widget](../capabilities#widget)

| Option    | Description                        | Option type |
|-----------|------------------------------------|-------------|
| `widget`  | The currently displayed widget's data. | `object`    |

### [All page targets](./targets#pages)

| Option      | Description                         | Option type |
|-------------|-------------------------------------|-------------|
| `id`        | The currently displayed entity id.  | `string`    |
| `type`      | The currently displayed entity type | `string`    |
| `name`      | The currently displayed entity name | `string`    |
| `isLoading` | Whether the page is loading or not  | `boolean`   |
| `isMobile`  | True if the view not desktop.       | `boolean`   |
