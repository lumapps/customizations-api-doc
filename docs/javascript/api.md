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
- [setText](./api/functions#settext)
- [disable](./api/functions#disable)
- [getCurrentContent](./api/functions#getcurrentcontent)
- [getInternalUrl](./api/functions#getinternalurl)
- [displayNotification](./api/functions#displaynotification)
- [addWidgetFilters](./api/functions#addwidgetfilters)
- [addSearchFilters](./api/functions#addsearchfilters)

## Reference

- [customize](./api/customize): the main function, its parameters, its configuration and the security of public site customizations.
- [events](./api/events): the events that a customization can listen to.
- [targets](./api/targets): the parts of the site that a customization can change.
- [placements](./api/placements): where a component goes, relative to its target.
- [components](./api/components): the LumApps components that a customization can render.
- [constants](./api/constants): the values that configure the components.
- [render](./api/render): the function that renders a component, and the targets that give it a context.
- [session](./api/session): the data of the current session.
- [functions](./api/functions): the other functions of `window.lumapps`.
- [CSS classes](./api/css-classes): the classes that a customization can use for spacing, typography and width.
- [icons](./api/icons): how to use icons in a customization.
