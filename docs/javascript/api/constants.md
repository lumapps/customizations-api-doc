---
layout: default
title: Constants
nav_exclude: true
---

# Constants

Part of the JavaScript [API](../api) reference.

## Alignment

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

## ColorPalette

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
| `ColorPalette.dark`      | Will use the dark theme as the color the component. This is the default value for all components.                      | ![image](../assets/color-dark.png)   |
| `ColorPalette.light`     | Will use the light theme as the color of the component. Best used when the background container has a very dark color. | ![image](../assets/color-light.png)  |
| `ColorPalette.yellow`    | Will use the yellow LumApps color as the color of the component.                                                       | ![image](../assets/color-yellow.png) |
| `ColorPalette.blue`      | Will use the blue LumApps color as the color of the component.                                                         | ![image](../assets/color-blue.png)   |
| `ColorPalette.red`       | Will use the red LumApps color as the color of the component.                                                          | ![image](../assets/color-red.png)    |
| `ColorPalette.green`     | Will use the green LumApps color as the color of the component.                                                        | ![image](../assets/color-green.png)  |
| `ColorPalette.grey`      | Will use the grey LumApps color as the color of the component.                                                         | ![image](../assets/color-dark.png)   |

## Emphasis

```js
window.lumapps.customize(({ constants }) => {
    const { Emphasis } = constants;
});
```

`Emphasis` is a key/value object that provides the possible emphasis for a component.

| Option               | Description                                                            | Emphasis                                |
|----------------------|------------------------------------------------------------------------|-----------------------------------------|
| `Emphasis.primary`   | Determines that the button should be displayed with a high emphasis.   | ![image](../assets/emphasis-high.png)    |
| `Emphasis.secondary` | Determines that the button should be displayed with a medium emphasis. | ![image](../assets/emphasis-medium.png)  |
| `Emphasis.dark`      | Determines that the button should be displayed with a low emphasis.    | ![image](../assets/emphasis-low.png)     |

## Kind

```js
window.lumapps.customize(({ constants }) => {
    const { Kind } = constants;
});
```

`Kind` is a key/value object that provides the possible kinds for a component. Mostly used for the `Message` component.

| Option         | Description                                                            | Kind                                |
|----------------|------------------------------------------------------------------------|-------------------------------------|
| `Kind.info`    | Determines that the message should be displayed with the kind info.    | ![image](../assets/kind-info.png)    |
| `Kind.success` | Determines that the message should be displayed with the kind success. | ![image](../assets/kind-success.png) |
| `Kind.error`   | Determines that the message should be displayed with the kind error.   | ![image](../assets/kind-error.png)   |
| `Kind.warning` | Determines that the message should be displayed with the kind warning. | ![image](../assets/kind-warning.png) |

## Orientation

```js
window.lumapps.customize(({ constants }) => {
    const { Orientation } = constants;
});
```

`Orientation` is a key/value object that provides the possible orientations for a component. Mostly used for the `FlexBox` component.

| Option                   | Description                                                                                      | Orientation                                   |
|--------------------------|--------------------------------------------------------------------------------------------------|-----------------------------------------------|
| `Orientation.horizontal` | Determines that components on the flexbox will be displayed horizontally one next to each other. | ![image](../assets/orientation-horizontal.png) |
| `Orientation.vertical`   | Determines that components on the flexbox will be displayed vertically one next to each other.   | ![image](../assets/orientation-vertical.png)   |

## Size

```js
window.lumapps.customize(({ constants }) => {
    const { Size } = constants;
});
```

`Size` is a key/value object that provides the possible sizes for a component.

![image](../assets/size.png)

## ThumbnailVariant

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

![image](../assets/thumbnail-variant.png)
