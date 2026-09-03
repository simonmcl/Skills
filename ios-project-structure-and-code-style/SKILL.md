---
name: ios-project-structure-and-code-style
description: A skill to use when structuring an iOS app and writing code in a consistent style.
---

# iOS Project Structure and Code Style

## Overview

Samples and guides on how to structure an iOS app project when using the MVVM, networking, mocking, and repository pattern skills, as well as some general code style rules


### Project structure

- Top level folders inside the project folder should be the following (only create the folder when needed, do not leave empty folders):
  - Models: A folder containing all the standalone structs and classes, not restricted to a specific feature. For example "RequestPayload" inside the ios-networking-and-mocking skill is confined to the NetworkingService.
  - Modules: A folder containing a sub folder for each user flow or feature of the app. Sub folder examples would be Login, Profile, Projects, Settings, etc. Each sub folder should contain UIViewControllers, ViewModels, and any other code unique to that features. UITableViewCells should be placed inside a separate sub folder called "Cells", inside the feature sub folder. For example: Modules > Profile > Cells > ProfileTableViewCell.swift
  - Services: A folder containing any service classes that interact with an external system. Example: NetworkingService, LocationService, PushNotificationService, DiskService, etc.
  - Stores: A folder containing all the repository pattern store classes. Example: ProfileStore, ProjectStore, CollectionStore, etc.
  - Fonts: A folder containing all the custom font files used by the app.
  - Controls: A folder containing any custom UI controls used across the app. Example: CustomButton, CustomTextField, etc.
  - Extensions: A folder containing any extensions to existing classes, structs, or enums. Example: String+Extensions.swift, UIView+Extensions.swift, etc.
  - PropertyWrappers: A folder containing any custom property wrappers used across the app. Example: UserDefaultPropertyWrapper.swift, etc.
  - Shared: A folder containing any code that is shared across many different modules, features, or flows. Such as Theme files, Colors, Utilities, Formatters, etc.
- The only files that should not be inside a folder are the AppDelegate.swift, SceneDelegate.swift, info.plist, ExportOptions.plist, Assets.xcassets, Localisation related files, and any other files that are required by Xcode to build the app. All other files should be inside a folder. Any files such as a "MainViewController", "MainTabBarController", "RootViewController", "RootContainer", "AdaptiveAppContainerViewController", etc, should be placed inside a folder called "Root" inside the modules folder.
- Unit tests and UITests should remain in their default folders


### Code style

- Use tabs for indentation, not spaces
- Use vertical whitespace to separate groups of properties. Example:

Instead of:

```Swift
class Example {
  struct ExampleStruct {
    var property1: String
    var property2: String
    var property3: String
  }
  
  private var property1: String
  private var property2: String
  public var property3: String
}
```

Do this:

```Swift
class Example {
  
  struct ExampleStruct {
    var property1: String
    var property2: String
    var property3: String
  }
  
  private var property1: String
  private var property2: String
  
  public var property3: String
}
```

- Avoid newlining each parameter in a function call or definition, unless it exceeds 5. Example:

Instead of:

```Swift
private nonisolated static func logRequest(
		_ request: URLRequest,
		authTokenWasAdded: Bool
	) {
    // code
  }
```

Do this:

```Swift
private nonisolated static func logRequest(_ request: URLRequest, authTokenWasAdded: Bool) {
  // code
}
```


## Swift Packages

- Never, under ANY circumstances, attempt to modify the local checkout of a Swift Package to fix a bug or add a feature.
  - Any such changes must ALWAYS be made in the original repository or a fork of the original repository, and then a new version of the package must be released.
  - If you encounter an issue that requires a change to a Swift Package, stop and inform the user that changes are needed and allow them to decide on the next course of action. The user may also be the author and can make the changes themselves or with your assistance, they may want to review the external package before deciding, or they may opt to abandon the feature/change entirely and take a different approach.
  - Suggesting solutions in this situation is fine, and helpful. Deciding without user input to edit the local checkout, that is not being monitoring by Git, is never an acceptable choice.