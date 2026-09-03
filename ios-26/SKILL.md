---
name: ios-26
description: iOS 26 introduced a large number of changes while introducing Liquid Glass. A large amount of functionality was added, but also certain things were removed, like the ability to customise UITabBars. AI agents often struggle with a lot of these new aspects as there is so much training data that says it can be done, but it no longer can. This skill is designed to help AI agents understand the new iOS 26 features and how to work with them.
---

# iOS 26

## Overview

This skill provides a list of do's and don'ts for various aspects of iOS 26, to help improve the quality of AI generated code and UI for iOS 26 apps.


## Badge icons for UINavigationBar buttons

- New in iOS 26 is `UIBarButtonItem.Badge` a struct that allows you to add a badge icon to a `UIBarButtonItem` in a `UINavigationBar`.
- Do not use a custom view or label to add badge icons to buttons in navigation bars. Instead create an instance of `UIBarButtonItem.Badge` using one of its static methods, customise it, and assign it to the button.
- Example:

```swift
var badge = UIBarButtonItem.Badge.count(1)
badge.backgroundColor = .systemRed
badge.foregroundColor = .white
navigationItem.leftBarButtonItem?.badge = badge
```


## UITabBar customisation

- When targeting iOS 26, the default `UITabBar` now has a liquid glass effect and it now ignores certain customisations that were previously possible, such as:
  - Changing the background colour.
  - Changing the unselected item tint colour. UITabBar now uses white for unselected items when the phone is in dark mode, and black for unselected items when the phone is in light mode. UITabBar will ignore attempts to set`tabBar.unselectedItemTintColor`directly on the object, and any attempt to set the value via the appearance proxy. You can only set the tint colour os selected items
- If requested to try make these changes, inform the user that its not possible and give them the choice of sticking with the default liquid glass effect, or using a custom tab bar implementation instead.
  
  