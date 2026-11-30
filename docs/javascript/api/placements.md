---
layout: default
title: Placements
nav_exclude: true
---

# Placements

Part of the JavaScript [API](../api) reference.

`placement` is a key/value object that holds the available placements that can be used for customizing LumApps.

This variable allows developers to avoid figuring out which ids to use in order to customize a specific target, and it also defines the available palcements that can be customized. As of now, these are the values for this object:

| Placement           | Description                                                  |
|---------------------|--------------------------------------------------------------|
| `placement.ABOVE`   | Places the customized component at the top of the target.    |
| `placement.UNDER`   | Places the customized component at the bottom of the target. |
| `placement.LEFT`    | Places the customized component at the left of the target.   |
| `placement.RIGHT`   | Places the customized component at the right of the target.  |
| `placement.REPLACE` | Replaces the target for the customized component.            |



**Note:** not all placements are compatible with every single target. Please take a look at this compatibility in the [capabilities](../capabilities.md) documentation.
