---
layout: default
title: Events
nav_exclude: true
---

# Events

Part of the JavaScript [API](../api) reference.

`events` is a key/value object that holds the available events that can be subcribed to on LumApps. This variable allows developers to avoid figuring out which ids to use in order to listen to a specific event, and it also defines the available events that can be used for customization. As of now, these are the values for this object:

| Target                           | Description                                                                         | Compatibilities                                        |
|----------------------------------|-------------------------------------------------------------------------------------|--------------------------------------------------------|
| `events.NAVIGATION`              | Event id for user navigation events.                                                | [Documentation](#event-navigation)                     |
| `events.SEARCH`                  | Event id for the user search page interaction events.                               | [Documentation](#event-search)                         |
| `events.WIDGET_RENDERED`         | Event id for the event triggered after rendering a widget.                          | [Documentation](#event-widget-rendered)                |
