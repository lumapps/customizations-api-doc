---
layout: default
title: Components
nav_exclude: true
---

# Components

Part of the JavaScript [API](../api) reference.

## Avatar

![Component Avatar](../assets/component-avatar.png "Component Avatar")

```js
window.lumapps.customize(({ components, constants }) => {
    const { Avatar } = components;
    const { Size } = constants;

    const component = Avatar({
        image: 'https://url.to.image.com',
        size: Size.s,
        className: 'avatar-custom-css-class'
    });
})
```

`Avatar` options:

| Option      | Description                                                         | Is required? | Option type                             | Default Value |
|-------------|---------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `image`     | Url of the image to be used when rendering the avatar               | Yes          | `string`                                | `undefined`   |
| `size`      | Size of the avatar.                                                 | No           | [`Size`](./constants#size)                         | `Size.m`      |
| `className` | CSS class that will be applied directly into the wrapper container. | No           | `string` or [css classes](./css-classes) | `undefined`   |

## Badge

![Component Badge](../assets/component-badge.png "Component Badge")

```js
window.lumapps.customize(({ components, constants }) => {
    const { Badge } = components;
    const { ColorPalette } = constants;

    const component = Badge({
        color: ColorPalette.red,
        className: 'badge-custom-css-class',
        children: '4'
    });
})
```

`Badge` options:

| Option      | Description                                                         | Is required? | Option type                             | Default Value |
|-------------|---------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `children`  | String that will be displayed as the content of the badge.          | Yes          | `string`                                | `undefined`   |
| `size`      | Size of the avatar.                                                 | No           | [`Size`](./constants#size)                         | `Size.m`      |
| `className` | CSS class that will be applied directly into the wrapper container. | No           | `string` or [css classes](./css-classes) | `undefined`   |

## Bookmark

![Component Bookmark](../assets/component-bookmark.png "Component Bookmark")

```js
window.lumapps.customize(({ components, constants }) => {
    const { Bookmark } = components;

    const component = Bookmark({
        title: 'Test',
        link: 'https://google.com',
        icon: 'https://link-to-image.com',
    });
})
```

`Bookmark` options:

| Option      | Description                                | Is required? | Option type                             | Default Value |
|-------------|--------------------------------------------|--------------|-----------------------------------------|---------------|
| `title`     | Bookmark title to display.                 | Yes          | `string`                                | `undefined`   |
| `link`      | Bookmark link to display.                  | No           | `string`                                | `undefined`   |
| `icon`      | Bookmark icon to display, should be a URL  | Yes          | `string`                                | `undefined`   |

## Button

![Component Button](../assets/component-button.png "Component Button")

```js
window.lumapps.customize(({ components, constants }) => {
    const { Button } = components;
    const { Size, ColorPalette, Emphasis } = constants;

    const onClick = () => {
        console.log('on button click!')
    };

    const component = Button({
        children: 'Help',
        className: 'button-custom-css-class',
        leftIcon: 'help',
        onClick,
        emphasis: Emphasis.low,
    });
})
```

`Button` options:

| Option          | Description                                                           | Is required? | Option type                                   | Default Value          |
|-----------------|-----------------------------------------------------------------------|--------------|-----------------------------------------------|------------------------|
| `children`      | String that will be displayed as the content of the button.           | Yes          | `string`                                      | `undefined`            |
| `aria-label`    | Aria label to be displayed on the rendered button.                    | Yes          | string                                        | `undefined`            |
| `size`          | Size of the button.                                                   | No           | [`Size`](./constants#size)                               | `Size.m`               |
| `className`     | CSS class that will be applied directly into the wrapper container.   | No           | `string` or [css classes](./css-classes)       | `undefined`            |
| `color`         | Color to be used for the button component.                            | No           | [`ColorPalette`](./constants#color-palette)              | `ColorPalette.primary` |
| `onClick`       | The callback to execute when clicking on this item.                   | No           | `function`                                    | `undefined`            |
| `emphasis`      | Emphasis variant.                                                     | No           | [Emphasis](./constants#emphasis)                         | `Emphasis.high`        |
| `hasBackground` | Whether or not the button has a background color.                     | No           | `boolean`                                     | `false`                |
| `isDisabled`    | Whether the component should be displayed in a disabled state or not. | No           | `boolean`                                     | `false`                |
| `name`          | Native button name property.                                          | No           | `string`                                      | `undefined`            |
| `href`          | Native anchor property. Renders a `<button>` or an `<a>` accordingly.  | No           | `string`                                      | `undefined`            |
| `target`        | To be used in combination with `href`                                 | No           | `"_self" or "_blank" or "_parent" or "_top".` | `undefined`            |
| `type`          | Native button type.                                                   | No           | `string`                                      | `undefined`            |
| `leftIcon`      | Mdi icon id to be displayed on the left hand side of the button.      | No           | [icon](./icons)                          | `undefined`            |
| `rightIcon`     | Mdi icon id to be displayed on the right hand side of the button.     | No           | [icon](./icons)                          | `undefined`            |

## Chip

![Component Chip](../assets/component-chip.png "Component Chip")

```js
window.lumapps.customize(({ components, constants }) => {
    const { Chip, Icon } = components;
    const { Size, ColorPalette, Emphasis } = constants;

    const onAfterClick = () => {
        console.log('on after chip click!')
    };

    const onClick = () => {
        console.log('on chip click!')
    };

    const component = Chip({
        className: 'chip-custom-css-class',
        after: Icon({ icon: 'close' }),
        onAfterClick,
        onClick,
        emphasis: Emphasis.low,
        color: ColorPalette.primary,
        children: 'Chip',
    });
})
```

`Chip` options:

| Option          | Description                                                                   | Is required? | Option type                             | Default Value        |
|-----------------|-------------------------------------------------------------------------------|--------------|-----------------------------------------|----------------------|
| `children`      | String that will be displayed as the content of the Chip.                     | Yes          | `string`                                | `undefined`          |
| `size`          | Size of the component.                                                        | No           | [`Size`](./constants#size)                         | `Size.m`             |
| `className`     | CSS class that will be applied directly into the wrapper container.           | No           | `string` or [css classes](./css-classes) | `undefined`          |
| `color`         | Color to be used for the component.                                           | No           | [`ColorPalette`](./constants#color-palette)        | `ColorPalette.light` |
| `aria-label`    | Aria label to be displayed on the rendered button.                            | Yes          | string                                  | `undefined`          |
| `onClick`       | The callback to execute when clicking on this item.                           | No           | `function`                              | `undefined`          |
| `emphasis`      | Emphasis variant.                                                             | No           | [Emphasis](./constants#emphasis)                   | `Emphasis.high`      |
| `hasBackground` | Whether or not the button has a background color.                             | No           | `boolean`                               | `false`              |
| `after`         | Component that will be rendered inside the component but after `children`.  | No           | Component                               | `undefined`   |
| `before`        | Component that will be rendered inside the component but before `children`. | No           | Component                               | `undefined`   |
| `isDisabled`    | Whether the component should be displayed in a disabled state or not.         | No           | `boolean`                               | `false`              |
| `isHighlighted` | Whether the component should be displayed in a highlighted state or not.      | No           | `boolean`                               | `false`              |

## ContextualAction

![Component ContextualAction](../assets/component-contextual-action.png "Component ContextualAction")

```js
window.lumapps.customize(({ targets, components, render, placement, constants }) => {
    const { ContextualAction } = components;
    /**
     * This retrieves the current displayed content, so it can be used as input for creating the customization.
     */
    const currentContent = window.lumapps.getCurrentContent();

    render({
        placement: placement.UNDER,
        target: targets.CONTEXTUAL_ACTIONS,
        toRender: ContextualAction({
            /** The action label. */
            labelKey: 'Action',
            /** The action icon to display in the contextual menu. */
            icon: 'content-copy',
            /** Whether or not the action is disabled. */
            isDisabled: false,
            /** Whether the action should appear selected or not. */
            isSelected: false,
            /** The action tooltip. */
            tooltipLabelKey: 'Do something',
            /** Since we are displaying a link and not a clickable action, we pass link properties to the `action` property in order to configure our link */
            action: {
                href: `https://external.url.com/content/${currentContent.id}`,
                target: '_blank',
            },
        }),
    });
});
```

`ContextualAction` options:

| Option            | Description                                                           | Is required? | Option type                                   | Default Value |
|-------------------|-----------------------------------------------------------------------|--------------|-----------------------------------------------|---------------|
| `labelKey`        | The action label.                                                     | Yes          | `string`                                      | `undefined`   |
| `icon`            | Mdi icon id to be displayed on the left hand side of the button.      | Yes          | [icon](./icons)                          | `undefined`   |
| `action`          | Object or function that will determine what the action does.          | Yes          | `function () => void;`                        | `undefined`   |
| `action.href`     | URL where the user will be redirected if they click on the action     | Yes          | `string`                                      | `undefined`   |
| `action.target`   | URL target                                                            | No           | `"_self" or "_blank" or "_parent" or "_top".` | `undefined`   |
| `isDisabled`      | Whether the component should be displayed in a disabled state or not. | No           | `boolean`                                     | `false`       |
| `isSelected`      | Whether the action should appear selected or not.                     | No           | `boolean`                                     | `false`       |
| `tooltipLabelKey` | The action tooltip.                                                   | No           | `string`                                      | `undefined`   |

## IconButton

![Component Icon Button](../assets/component-icon-button.png "Component Icon Button")

```js
window.lumapps.customize(({ components, constants }) => {
    const { Button } = components;
    const { Size, ColorPalette, Emphasis } = constants;

    const onClick = () => {
        console.log('on icon button click!')
    };

    const component = IconButton({
        className: 'icon-button-custom-css-class',
        icon: 'help',
        onClick,
        emphasis: Emphasis.low,
        color: ColorPalette.primary,
    });
})
```

`IconButton` options:

| Option          | Description                                                           | Is required? | Option type                                   | Default Value          |
|-----------------|-----------------------------------------------------------------------|--------------|-----------------------------------------------|------------------------|
| `icon`          | Mdi icon id to be displayed.                                          | Yes          | [icon](./icons)                          | `undefined`            |
| `aria-label`    | Aria label to be displayed on the rendered button.                    | Yes          | string                                        | `undefined`            |
| `size`          | Size of the component.                                                | No           | [`Size`](./constants#size)                               | `Size.m`               |
| `className`     | CSS class that will be applied directly into the wrapper container.   | No           | `string` or [css classes](./css-classes)       | `undefined`            |
| `color`         | Color to be used for the button component.                            | No           | [`ColorPalette`](./constants#color-palette)              | `ColorPalette.primary` |
| `onClick`       | The callback to execute when clicking on this item.                   | No           | `function`                                    | `undefined`            |
| `emphasis`      | Emphasis variant.                                                     | No           | [Emphasis](./constants#emphasis)                         | `Emphasis.high`        |
| `hasBackground` | Whether or not the button has a background color.                     | No           | `boolean`                                     | `false`                |
| `isDisabled`    | Whether the component should be displayed in a disabled state or not. | No           | `boolean`                                     | `false`                |
| `name`          | Native button name property.                                          | No           | `string`                                      | `undefined`            |
| `href`          | Native anchor property. Renders a `<button>` or an `<a>` accordingly.  | No           | `string`                                      | `undefined`            |
| `target`        | To be used in combination with `href`                                 | No           | `"_self" or "_blank" or "_parent" or "_top".` | `undefined`            |
| `type`          | Native button type.                                                   | No           | `string`                                      | `undefined`            |

## Icon

![Component Icon](../assets/component-icon.png "Component Icon")

```js
window.lumapps.customize(({ components, constants }) => {
    const { Icon } = components;
    const { Size, ColorPalette } = constants;

    const component = Icon({
        className: 'icon-custom-css-class',
        icon: 'help',
        color: ColorPalette.primary,
        hasShape: true,
    });
})
```

`Icon` options:

| Option      | Description                                                                           | Is required? | Option type                             | Default Value          |
|-------------|---------------------------------------------------------------------------------------|--------------|-----------------------------------------|------------------------|
| `icon`      | Mdi icon id to be displayed.                                                          | Yes          | [icon](./icons)                    | `undefined`            |
| `size`      | Size of the component.                                                                | No           | [`Size`](./constants#size)                         | `Size.m`               |
| `className` | CSS class that will be applied directly into the wrapper container.                   | No           | `string` or [css classes](./css-classes) | `undefined`            |
| `color`     | Color to be used for the button component.                                            | No           | [`ColorPalette`](./constants#color-palette)        | `ColorPalette.primary` |
| `hasShape`  | Boolean that represents whether or not the button has a round shape around it or not. | No           | `boolean`                               | `false`                |

## FlexBox

The FlexBox component is a helper component that allows displaying multiple components using a `flexbox` display, in order to minimize the amount of CSS that needs to be added in order to display your components in a certain way.

```js
window.lumapps.customize(({ components, constants }) => {
    const { Chip, Icon, FlexBox } = components;
    const { Orientation } = constants;

    const component = FlexBox({
        children: [
            Chip({ children: 'Chip 1' }),
            Chip({ children: 'Chip 2' }),
            Chip({ children: 'Chip 3' }),
        ],
        orientation: Orientation.horizontal
    });
})
```

`FlexBox` options:

| Option        | Description                                                                                  | Is required? | Option type                             | Default Value |
|---------------|----------------------------------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `children`    | Single component or list of components that will be rendered inside the `FlexBox` component. | Yes          | Component or Component[]                | `undefined`   |
| `orientation` | Orientation to be used for displaying the provided components.                               | No           | [Orientation](./constants#orientation)             | `undefined`   |
| `className`   | CSS class that will be applied directly into the wrapper container.                          | No           | `string` or [css classes](./css-classes) | `undefined`   |
| `fillSpace`   | Boolean that determines whether the "content filling space" is enabled or not.               | No           | `boolean`                               | `false`       |
| `noShrink`    | Boolean that determines whether the "content shrink" is disabled or not.                     | No           | `boolean`                               | `false`       |
| `wrap`        | Boolean that determines whether the "flex wrap" is enabled or not.                           | No           | `boolean`                               | `false`       |
| `gap`         | Gap space between flexbox items.                                                             | No           | "Size.big", "Size.tiny", "Size.regular", "Size.medium", "Size.huge"    [Size](./constants#size)                            | `undefined`   |
| `hAlign`      | Flex horizontal alignment.                                                                   | No           | [Alignment](./constants#alignment)                 | `undefined`   |
| `vAlign`      | Flex vertical alignment.                                                                     | No           | [Alignment](./constants#alignment)                 | `undefined`   |

## Dropdown

![Component Dropdown](../assets/component-dropdown.png "Component Dropdown")

```js
window.lumapps.customize(({ components }) => {
    const { DropdownSection, DropdownItem, Dropdown } = components;

    const component = Dropdown({
            children: DropdownSection({
                children: [
                    DropdownItem({
                        title: 'Google Drive',
                        icon: 'google-drive',
                        href: 'https://drive.google.com/',
                    }),
                    DropdownItem({
                        title: 'Google Docs',
                        icon: 'text-box',
                        href: 'https://docs.google.com/document',
                    }),
                    DropdownItem({
                        title: 'Google Slides',
                        icon: 'play-box-outline',
                        href: 'https://docs.google.com/presentation/',
                    }),
                ],
                header: 'Google',
            }),
            label: 'Utils',
        }),
    });
});
```

`Dropdown` options:

| Option             | Description                                                                                  | Is required? | Option type                             | Default Value |
|--------------------|----------------------------------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `children`         | Single component or list of components that will be rendered inside the `Dropdown` component.| Yes          | Component or Component[]                | `undefined`   |
| `label`            | String to be displayed on the button that triggers the dropdown.                             | Yes          | `string`                                | `undefined`   |
| `className`        | CSS class that will be applied directly into the wrapper container.                          | No           | `string` or [css classes](./css-classes) | `undefined`   |
| `buttonProps`      | Properties that will be passed to the button component that triggers the dropdown.           | No           | [button options](#button)               | `undefined`   |
| `onClose`          | Callback to be executed once the dropdown is closed.                                         | No           | `function () => void`                   | `undefined`   |
| `closeOnClickAway` | Boolean that determines whether a click anywhere out of the Dropdown would close it or not.  | No           | `boolean`                               | `false`       |
| `closeOnClick`     | Boolean that determines whether to close the Dropdown when clicking in it or not.            | No           | `boolean`                               | `false`       |
| `closeOnEscape`    | Boolean that determines whether an escape key press would close the Dropdown or not.         | No           | `boolean`                               | `false`       |

`DropdownSection` options:

| Option     | Description                                                                                          | Is required? | Option type              | Default Value |
|------------|------------------------------------------------------------------------------------------------------|--------------|--------------------------|---------------|
| `children` | Single component or list of components that will be rendered inside the `DropdownSection` component. | Yes          | Component or Component[] | `undefined`   |
| `header`   | Text that will be displayed as the title of the dropdown section.                                    | Yes          | `string`                 | `undefined`   |

`DropdownItem` options:

| Option         | Description                                                                 | Is required? | Option type                             | Default Value |
|----------------|-----------------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `title`        | Text to be displayed on the `DropdownItem` component.                       | Yes          | `string`                                | `undefined`   |
| `href`         | Link that the user will be redirected to when the dropdown item is clicked. | Yes          | `string`                                | `undefined`   |
| `onClick`      | Callback to be executed when clicking on this item.                         | No           | `function () => void`                   | `undefined`   |
| `icon`         | Mdi icon id to be displayed.                                                | No           | [icon](./icons)                    | `undefined`   |
| `className`    | CSS class that will be applied directly into the wrapper container.         | No           | `string` or [css classes](./css-classes) | `undefined`   |
| `openInNewTab` | Boolean that determines whether the link should be opened in a new tab.     | No           | `boolean`                               | `false`       |

## Link

![Component Link](../assets/component-link.png "Component Link")

```js
window.lumapps.customize(({ components }) => {
    const { Link } = components;

    const component = Link({
        children: 'Link text',
        href: 'https://google.com',
    });
});
```

`Link` options:

| Option     | Description                                                        | Is required? | Option type                                   | Default Value          |
|------------|--------------------------------------------------------------------|--------------|-----------------------------------------------|------------------------|
| `children` | Text to be displayed on the `Link` component.                      | Yes          | `string`                                      | `undefined`            |
| `href`     | Link that the user will be redirected to when the link is clicked. | Yes          | `string`                                      | `undefined`            |
| `color`    | Color to be used for the button component.                         | No           | [`ColorPalette`](./constants#color-palette)              | `ColorPalette.primary` |
| `target`   | To be used in combination with `href`                              | No           | `"_self" or "_blank" or "_parent" or "_top".` | `undefined`            |

## List

![Component List](../assets/component-list.png "Component List")

```js
window.lumapps.customize(({ targets, components, constants }) => {
    const { List, ListItem, ListDivider, ListSubheader, Icon } = components;
    const { Size } = constants;

    const onCopyClick = () => {
        console.log('on copy clicked');
    }

    const component = List({
        children: [
            ListSubheader({ children: 'Copy Actions' }),
            ListItem({
                children: 'Copy',
                'aria-label': 'Copy',
                size: Size.tiny,
                onItemSelected: onCopyClick,
                href: '/copy'
                before: Icon({
                    icon: 'content-copy',
                    size: Size.xs,
                }),
            }),
            ListDivider(),
            ListSubheader({ children: 'Share' }),
            ListItem({
                children: 'Share to Slack',
                'aria-label': 'Share to Slack',
                size: Size.tiny,
                before: Icon({
                    icon: 'share',
                    size: Size.xs,
                }),
            }),
            ListItem({
                children: 'Share to Linkedin',
                'aria-label': 'Share to Linkedin',
                size: Size.tiny,
                before: Icon({
                    icon: 'share',
                    size: Size.xs,
                }),
            }),
        ]
    });
});
```

`List` options:

| Option      | Description                                                                               | Is required? | Option type                             | Default Value |
|-------------|-------------------------------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `children`  | Single component or list of components that will be rendered inside the `List` component. | Yes          | Component or Component[]                | `undefined`   |
| `className` | CSS class that will be applied directly into the wrapper container.                       | No           | `string` or [css classes](./css-classes) | `undefined`   |

`ListDivider` has no options.

`ListSubheader` options:

| Option      | Description                                                         | Is required? | Option type                             | Default Value |
|-------------|---------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `children`  | Text that will be displayed inside the ListSubheader.               | Yes          | `string`                                | `undefined`   |
| `className` | CSS class that will be applied directly into the wrapper container. | No           | `string` or [css classes](./css-classes) | `undefined`   |

`ListItem` options:

| Option           | Description                                                                 | Is required? | Option type                             | Default Value |
|------------------|-----------------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `children`       | String that will be rendered inside the list item.                          | Yes          | `string`                                | `undefined`   |
| `className`      | CSS class that will be applied directly into the wrapper container.         | No           | `string` or [css classes](./css-classes) | `undefined`   |
| `after`          | Component that will be rendered inside the list item but after `children`.  | No           | Component                               | `undefined`   |
| `before`         | Component that will be rendered inside the list item but before `children`. | No           | Component                               | `undefined`   |
| `className`      | CSS class that will be applied directly into the wrapper container.         | No           | `string` or [css classes](./css-classes) | `undefined`   |
| `onItemSelected` | Callback to be executed when clicking on this item.                         | No           | `function () => void`                   | `undefined`   |
| `isDisabled`     | Whether the component should be displayed in a disabled state or not.       | No           | `boolean`                               | `false`       |
| `size`           | Size of the component.                                                      | No           | [`Size`](./constants#size)                         | `Size.m`      |
| `isHighlighted`  | Whether the component should be displayed in a highlighted state or not.    | No           | `boolean`                               | `false`       |

## Message

![Component Message](../assets/component-message-info.png "Component Message")

```js
window.lumapps.customize(({ components, constants }) => {
    const { Message } = components;
    const { Kind } = constants;

    const component = Message({
        className: 'general-message',
        kind: Kind.info,
        children: 'Message above all pages',
        hasBackground: true,
    });
});
```

`Message` options:

| Option          | Description                                                                           | Is required? | Option type                             | Default Value |
|-----------------|---------------------------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `children`      | String that will be rendered inside the message.                                      | Yes          | `string`                                | `undefined`   |
| `kind`          | Message kind, which will determine the look and feel of the final rendered component. | Yes          | [Kind](./constants#kind)                           | `undefined`   |
| `className`     | CSS class that will be applied directly into the wrapper container.                   | No           | `string` or [css classes](./css-classes) | `undefined`   |
| `hasBackground` | Whether or not the button has a background color.                                     | No           | `boolean`                               | `false`       |

## Card

The `Card` component is a simple layout component used to display content in a frame with a default background and padding.

![Component Card](../assets/component-card.png "Component Card")

```js
window.lumapps.customize(({ components, constants }) => {
    const { Card } = components;
    const { Kind } = constants;

    const component = Card({
        className: 'general-card',
        children: 'Card content',
        as: 'section',
    });

});
```

`Card` options:

| Option          | Description                                                                           | Is required? | Option type                             | Default Value |
|-----------------|---------------------------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `children`    | Single component or list of components that will be rendered inside the `Card` component. | Yes          | Component or Component[]                | `undefined`   |
| `className`     | CSS class that will be applied directly into the wrapper container.                   | No           | `string` or [css classes](./css-classes) | `undefined`   |
| `as` | The element to use instead of `section`                                    | No           | `string`                               | `article`       |

## RawHTML

RawHTML is a helper component that can be used when we need to render a specific HTML structure that cannot be achieved without using the out-of-the-box components of the Customizations API. It is definitely a powerful component, since it allows rendering any HTML whatsoever. However, since it does not use anything from the provided components, the HTML generated does not reuse any styles and does not maintain a visual coherence with the page and the other components displayed on it.

If you are looking for a component to render simple text HTML tags like `span`, `p` or `h1`, please take a look at the [Text](#text) component.

```js
window.lumapps.customize(({ components }) => {
    const { RawHTML } = components;

    const component = RawHTML({
        html: '<div>This is a custom HTML</div>'
    });
});
```

`RawHTML` options:

| Option      | Description                                                         | Is required? | Option type                             | Default Value |
|-------------|---------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `html`      | HTML to render.                                                     | Yes          | `string`                                | `undefined`   |
| `className` | CSS class that will be applied directly into the wrapper container. | No           | `string` or [css classes](./css-classes) | `undefined`   |

## Text

```js
window.lumapps.customize(({ components, constants }) => {
    const { Text } = components;
    const { ColorPalette, Typography } = constants;

    const component = Text({
        children: 'Hello!',
        color: ColorPalette.blue,
        textAs: 'h2',
    });
});
```

`Text` options:

| Option       | Description                                                         | Is required? | Option type                             | Default Value |
|--------------|---------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `children`   | Text to be displayed.                                               | Yes          | `string`                                | `undefined`   |
| `textAs`     | HTML tag to use for the displayed text.                             | No           | `span`, `p`, `h1, h2, h3, h4..`, 'label'| `undefined`   |
| `className`  | CSS class that will be applied directly into the wrapper container. | No           | `string` or [css classes](./css-classes) | `undefined`   |
| `color`      | Color to be used for the button component.                          | No           | [`ColorPalette`](./constants#color-palette)        | `ColorPalette.primary` |
| `typography` | Typography variant.                                                 | No           | [`Typography`](./constants#typography)             | `Typography.body1`   |

## Thumbnail

![Component Thumbnail](../assets/component-thumbnail.png "Component Thumbnail")

```js
window.lumapps.customize(({ components, constants }) => {
    const { Thumbnail } = components;
    const { Size, ThumbnailVariant } = constants;

    const component = Thumbnail({
        image: 'https://url.to.image',
        size: Size.m,
        variant: ThumbnailVariant.rounded,
    });
});
```

`Thumbnail` options:

| Option      | Description                                                         | Is required? | Option type                             | Default Value |
|-------------|---------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `image`     | URL of the image to be displayed.                                   | Yes          | `string`                                | `undefined`   |
| `className` | CSS class that will be applied directly into the wrapper container. | No           | `string` or [css classes](./css-classes) | `undefined`   |
| `size`      | Size of the component.                                              | No           | [`Size`](./constants#size)                         | `Size.m`      |
| `variant`   | Border variant for the image.                                       | No           | [ThumbnailVariant](./constants#thumbnail-variant)  | `undefined`   |

## Dialog

![Component Dialog](../assets/component-dialog.png "Component Dialog")

```js
window.lumapps.customize(({ components }) => {
    const { RawHTML, Dialog } = components;

   const component = Dialog({
        isOpen: true,
        header: RawHTML({ html: '<span class="lumx-typography-title">Welcome to your site\'s on boarding message!</span>' }),
        accept: {
            label: 'OK',
            onClick: onAccept,
        },
        body: RawHTML({
            html: `
                <p>
                    A warm welcome and lots of good wishes on becoming part of our growing team. Congratulations and on behalf of all the members. We are all happy and excited about your inputs and contribution to our company!
                </p>
                <br/>
            `,
        }),
    });
});
```

`Dialog` options:

| Option         | Description                                                                                              | Is required? | Option type              | Default Value |
|----------------|----------------------------------------------------------------------------------------------------------|--------------|--------------------------|---------------|
| `body`         | Single component or list of components that will be rendered inside the `Dialog` component.              | Yes          | Component or Component[] | `undefined`   |
| `header`       | Single component or string that will be rendered at the top of the modal, as the header.                 | Yes          | Component or Component[] | `undefined`   |
| `accept`       | Options that will impact the look and feel of the button displayed on the right bottom side of the page. | Yes          | [Button](#button)        | `undefined`   |
| `accept.label` | Text that will be displayed inside the button. If not set, the button is not rendered.                   | Yes          | string                   | `undefined`   |
| `cancel`       | Options that will impact the look and feel of the button displayed on the right bottom side of the page. | Yes          | [Button](#button)        | `undefined`   |
| `cancel.label` | Text that will be displayed inside the button. If not set, the button is not rendered.                   | Yes          | string                   | `undefined`   |
| `isOpen`       | Whether the modal should be opened or not.                                                               | No           | `boolean`                | `false`       |
| `onClose`      | Callback to be executed once the modal is closed.                                                        | No           | `function () => void`    | `undefined`   |
| `size`         | Size of the component.                                                                                   | No           | [`Size`](./constants#size)          | `Size.m`      |


**IMPORTANT:** The Dialog component is meant to be used only one time during the life cycle of a user's session. Meaning that this Dialog will be displayed, the user will close it, and the Dialog will not display again during the user's session. Reusing a Dialog and displaying it multiple times once it has already been closed is not supported.

## MicroApp

This component allows to display a [micro app](https://docs.lumapps.com/docs/ls/content/3975133065180467/knowledge-l40063457350627685) on any of the Customizations API extension points. This can be done by using the micro app's id (which can be retrieved from the [Installed extensions](https://docs.lumapps.com/docs/ls/content/5508517796380672/admin-l9568619807585214extensions#installed-extensions) section by browsing the tab `Information` of each extension) and using it.

For example, the following snippet will display a MicroApp above the Org. chart on the User's Profile.
```js
window.lumapps.customize(({ components, constants, render, placement, targets }) => {
    const { MicroApp, Card } = components;

    render({
        placement: placement.ABOVE,
        target: targets.USER_PROFILE_ORG_CHART,
        toRenderWithContext: () => {
            return Card({
                className: 'user-about-page__micro-app',
                children: [
                    MicroApp({
                        id: '<your micro app id>'
                    }),
                ],
            });
        },
    });
})
```

`MicroApp` options:

| Option      | Description                                                         | Is required? | Option type                             | Default Value |
|-------------|---------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `id`        | The id of the micro app you want to display                         | Yes          | `string`                                | `undefined`   |

**IMPORTANT:** Micro Apps can vary when it comes to their size, so it is imperative that, when integrating a Micro App with any of the Customizations API extension points, the developer makes sure that the used Micro App does not tamper with the default layout of the page and its surroundings. Is up to the developer to make sure that the customized feature does not impact LumApps's out-of-the-box functionalities.

## Extension

This component allows to display an installed [marketplace extension](https://docs.lumapps.com/docs/ls/content/5508517796380672/admin-l9568619807585214extensions) on any of the Customizations API extension points, without having to use an Extension widget. The extension is identified by its installed extension id, which can be retrieved from the [Installed extensions](https://docs.lumapps.com/docs/ls/content/5508517796380672/admin-l9568619807585214extensions#installed-extensions) section by browsing the tab `Information` of each extension.

The extension is rendered with the global settings configured in the administration, and with the `properties` provided in the customization. These `properties` follow the same contract as the settings of the Extension widget and are passed to the extension untouched.

For example, the following snippet will display an extension right under the main navigation.
```js
window.lumapps.customize(({ components, render, placement, targets }) => {
    const { Extension } = components;

    render({
        placement: placement.UNDER,
        target: targets.NAVIGATION,
        toRender: Extension({
            id: '<your installed extension id>',
            properties: { title: 'Hello from the customization API' },
        }),
    });
})
```

`Extension` options:

| Option       | Description                                                                                                   | Is required? | Option type            | Default Value |
|--------------|---------------------------------------------------------------------------------------------------------------|--------------|------------------------|---------------|
| `id`         | The id of the installed extension you want to display                                                         | Yes          | `string`               | `undefined`   |
| `properties` | Properties handed to the extension's `content` component. Same contract as the Extension widget settings.     | No           | `object`               | `undefined`   |
| `className`  | Class name that will be added to the component's root element.                                                | No           | `string`               | `undefined`   |
| `theme`      | Theme applied to the extension, useful when the extension is rendered over a dark background.                  | No           | `'light'` or `'dark'`  | `'light'`     |

Nothing is rendered when the extension cannot be resolved: if the id does not match any installed extension, or if the extension bundle fails to load, the customization is silently skipped and the page keeps rendering normally.

**IMPORTANT:** Extensions are developed outside of LumApps and can vary a lot when it comes to their size and behaviour, so it is imperative that, when integrating an extension with any of the Customizations API extension points, the developer makes sure that the used extension does not tamper with the default layout of the page and its surroundings. Is up to the developer to make sure that the customized feature does not impact LumApps's out-of-the-box functionalities.

## Skeletons

Skeleton are primitives shapes which mimic a piece of content in a recognizable way. It communicate loading states. There are three variants:

Circular Skeleton:

![Component Skeleton circle](../assets/component-skeleton-circle.png "Component Skeleton circle")

```js
window.lumapps.customize(({ components, constants }) => {
    const { SkeletonCircle } = components;
    const { Size } = constants;

   const component = SkeletonCircle({
        size: Size.m,
    });
});
```

| Option      | Description                                                         | Is required? | Option type                             | Default Value |
|-------------|---------------------------------------------------------------------|--------------|-----------------------------------------|---------------|
| `size`      | Size of the component.                                              | No           | [`Size`](./constants#size)                         | `Size.m`      |

Rectangular Skeleton:

![Component Skeleton rectangular](../assets/component-skeleton-rectangle.png "Component Skeleton rectangular")

```js
window.lumapps.customize(({ components, constants }) => {
    const { SkeletonRectangle } = components;
    const { Size } = constants;

   const component = SkeletonRectangle({
        width: Size.m,
        height: Size.m,
    });
});
```

| Option    | Description               | Is required? | Option type                      | Default Value |
|-----------|---------------------------|--------------|----------------------------------|---------------|
| `width`   | Width of the component.   | Yes          | [`Size`](./constants#size)                  | `undefined`   |
| `height`  | Height of the component.  | Yes          | [`Size`](./constants#size)                  | `undefined`   |
| `variant` | Variant of the component. | Yes          | `squared` or `rounded` or `pill` | `squared`     |

Typography Skeleton:

![Component Skeleton Typography](../assets/component-skeleton-typography.png "Component Skeleton Typography")

```js
window.lumapps.customize(({ components, constants }) => {
    const { SkeletonTypography } = components;
    const { Typography } = constants;

   const component = SkeletonTypography({
        typography: Typography.headline,
    });
});
```

| Option       | Description         | Is required? | Option type                 | Default Value |
|--------------|---------------------|--------------|-----------------------------|---------------|
| `typography` | Typography variant. | Yes          | [`Typography`](./constants#typography) | `undefined`   |
