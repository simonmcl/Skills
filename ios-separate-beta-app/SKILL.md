---
name: ios-separate-beta-app
description: Using TestFlight you are unable to keep the beta version installed at the same time as the production appstore version. This causes lots of issues when you want to have a long running or permanent beta program to let users test the latest features before they go live. This skill setups up an Xcode project to have 3 distinct apps (prod, beta, debug) with separate bundle IDs so that we can have all 3 installe at the same time.
---

# iOS Separate Beta App

## Overview

Setup a project to have separate Beta and Debug versions of the app so they can all be installed at the same time.


## Project Setup

Before continuing, make sure these steps have no already been applied to the project, do not attempt to keep making duplicates of the configurations and settings over and over, only do this once.

In order to setup the project, do the following:

- Duplicate the "Release" configuration in the project and name the new one "Beta"
- In the apps target, under "Build Settings", modify "Product Bundle Identifier" so that the debug option ends in ".debug" and the beta option ends in ".beta", with release remaining unchanged. For example: with a bundle id of `com.example.app` Release should be set to `com.example.app`, Debug should be `com.example.app.debug`, and Beta should be `com.example.app.beta`
- Create a folder inside the project folder called "AppIcons" and create 3 blank icon composer files named "AppIcon", "AppIcon_Beta", and "AppIcon_Debug"
- In the app targets Build Settings, update `ASSETCATALOG_COMPILER_APPICON_NAME` to have each option point to the correct file. For example: Release should be set to a value of `AppIcon`, Beta should be set to `AppIcon_Beta`, and Debug set to `AppIcon_Debug`
- Next we need to make new schemes so that we can easily switch between these variations while developiong and testing
  - Rename the current app scheme to append ` - Release` to the end of its name. Then duplicate it and replace the word "Release" with "Debug", and duplicate again replacing the word "Release" with "Beta".
  - Inside the Release scheme settings, set the Run action, Test action, Profile action, and Archive action to use the "Release" configuration
  - Inside the Beta scheme settings, set the Run action, Test action, Profile action, and Archive action to use the "Beta" configuration
  - Inside the Debug scheme settings, set the Run action, Test action, Profile action, and Archive action to use the "Debug" configuration
- In the root of the project folder (same level as info.plist) create 2 ExportOptions plist files named `ExportOptions` and `ExportOptions-Beta`. To start each one should have the below, the rest will be added later as the certificates are created and functionality setup:
  - `teamID` with the actual account teamID if known, or 3 X's if not
  - `destination` with a string value of `export`
  - `method` with a string value of `app-store-connect`
  - `uploadSymbols` with a boolean value of YES
  - `signingStyle` with a string value of `manual`
- Create 3 Entitlements plist files at the same level of the project as the info.plist, named with the project name followed by a dash and the configuration. For example: `AppName-Release`, `AppName-Beta`, `AppName-Debug`. Each version of the app may need different assocaited domains settings, and they should be supplied here. For example: The beta app may only respond to a beta version of the deeplink, or a universal link may only be connected to a staging site for beta and the production site for the live site.
- Inside the targets Build Settings, update "Code Signing Entitlements" to have each configuration point to its new corresponding file
- The ExportOptions and Entitlement files should be used to store any relevant settings, and build scripts should leverage these rather than building large/complex scripts