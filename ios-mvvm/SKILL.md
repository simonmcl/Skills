---
name: ios-mvvm
description: When using MVVM in an iOS app, use the swift package MvvmKit ( https://github.com/simonmcl/MvvmKit ) to bring a modern, simple, lightweight ViewModel structure to the app.
---

# iOS MVVM

## Overview

MvvmKit is a project aimed at bringing an incredibly simple and lightweight ViewModel structure into iOS apps. Its goal and the goal of this skill is simple. Use a standardized ViewModel structure across the entire app (where possible) to ensure ViewModels look and behave the same, simplifying Controller interaction and unit testing. Since the main goal of a ViewModel is to make unit testing easier, by extracting the controllers business logic away from view lifecycles, we want to ensure that every unit test can easily follow identical or similar entrypoints for every section of the app. MvvmKit achieves this by giving us a set of protocols to use for each use case, clearly defining what a ViewModel is and what problem it solves.


### Basic ViewModels

- When dealing with a basic screen that has no `UITableView` we create a ViewModel class, importing MvvmKit, and making the class conform to either `ViewModel` or `ViewModelWithInput`
- `ViewModel` is used when the Controller doesn't need to pass anything to the ViewModel for it to execute its business logic. For example, querying an API that requires no parameters or post data, simply fetching all of the relevant data. A reference can be found under the skill references folder titled `Basic-ViewModel.md`.
- `ViewModelWithInput` is used when the Controller needs to supply something to the ViewModel, such as a search query the user has typed in to a textfield, or a boolean to indicate a specific state is needed (e.g. force refresh to clear a cache). Here the ViewModel will create a struct with all the inputs required, specify it as a typealias, and complete the `load()` func definition. A reference can be found under the skill references folder titled `Basic-ViewModelWithInput.md`.
- Both types need to annotated with `@MainActor` and `@Observable` and import `Observation`. Example:

```Swift
import Observation

@MainActor
@Observable
class ViewModelTest: ViewModel {
  // ...
}
```

- Using `@Observable` means the controller will get automatically alerted to property updates, by overriding the updating properties function. Example:

```Swift
override func updateProperties() {
	super.updateProperties()

	self.profileNamelabel = self.viewModel.profileName
}
```

- All business logic should be performed inside the `load()` function, with any custom properties needed added to the ViewModel definition.
- The ViewModel will be responsible for triggering loading and error states by setting `isLoading` and `error` appropriately.
- It may be appropriate for the ViewModel to default `isLoading` to `true` in the ViewModel `init`, for example if the UI displays skeleton UI elements as placeholders when there is no data, or covers the screen with an activity indicator, etc, it might make sense to trigger that on screen load by defaulting `isLoading` to true. If you are unable to infer this from designs/examples, ask the user for guidance.


### UITableView ViewModels

- When dealing with either a `UITableViewController` or a `UIViewController` with a `UITableView` in it, the viewModel needs to conform to either `ViewModelWithTableView` if the viewModel takes in no input, or `ViewModelWithTableViewAndInput` if it does take in input.
- These ViewModels follow all the same rules as `ViewModel` or `ViewModelWithInput`, they should be annotated with `@MainActor` and `@Observable`, all logic needs to be in `load()`, loading triggered with `isLoading` and `error`. They only have two differences, each tableView ViewModel must declare a property named `tableViewData` of type `[UITableViewSectionModel]` and a function called `registerExternalCells(for: tableView)`.
- MvvmKit comes with a special `UITableView` extension that adds a new property called `tableViewData` of type `[UITableViewSectionModel]`. If this property is set to a value, the tableView will automatically become its own `dataSource`, and use the contents of this property to fill in the `UITableViewDataSource` methods like `numberOfSections`, `numberOfRowsInSection`, and `cellForRowAtIndexPath`. This greatly reduces the amount of boilerplate code needed to build screens.
- Each `UITableViewSectionModel` contains a `header` and `footer` string, which will be used to load `titleForHeaderInSection` and `titleForFooterInSection` if supplied. It also contains an array of `cellModels`, which are structs conforming to `UITableViewCellModel`.
- A struct conforming to `UITableViewCellModel` must create a property listing the class type of its corresponding `UITableViewCell` subclass, which must conform to `UITableViewCellMVVM`.
- A `UITableViewCellMVVM` must provide its own reuse identifier and a `setup` function that takes in a `UITableViewCellModel`.
- Any `UITableViewCells` created outside the `UITableView` must have their reuse identifiers registered with the `UITableView` before they can be used. The ViewModel will need to handle this as only it has insights into what cells are being used. Each tableView ViewModel must implement the `registerExternalCells(for: tableView)` function, to register all the cells. The tableView controller will trigger this before calling the ViewModels `load()` function.
- This process allows the ViewModel to simply populate the `tableViewData` property with models, and the tableView will then automatically handle the display of the cells.
- For an example, a reference can be found under the skill references folder titled `UITableView-ViewModel.md`.


### UITableView Expanding / Collapsing Sections
- MvvmKit includes a generic mechanism for expanding and collapsing sections, by creating and passing an instance of `UITableViewMutation` back to the controller.
- The controller will call the `expandSection(at indexPath: IndexPath)` function on the viewModel, which will update the `tableViewData` property with the new data, and return a `UITableViewMutation` instance.
- Because any changes to the `tableViewData` property will trigger the `updateProperties()` function, the controller must first create a property to allow the updateProperties function to skip this update. E.g. `private var isApplyingTableMutation = false`
- When expanding/collapsing the section, the controller code would look like this:

```Swift
isApplyingTableMutation = true
let mutation = viewModel.handleMoreTap(at: indexPath)
tableView.apply(mutation, tableViewData: viewModel.tableViewData)
isApplyingTableMutation = false
```

- The controllers updateProperties would look like this, ensuring only intended updates trigger a full refresh:

```Swift
override func updateProperties() {
	super.updateProperties()

	guard !isApplyingTableMutation else { return }

	tableView.tableViewData = viewModel.tableViewData
	tableView.reloadData()
}
```



### ViewModel do's and don'ts
- When the ViewModel is required to fetch network data, it is a good idea to store an array of the network model inside the ViewModel alongside `tableViewData`. These network models may be needed later on when trying to query additional data based on user events.
- Don't duplicate the `tableViewData` array structure. Do not create a variable called `rows` and store a 2D array of type `[[UITableViewCellModel]]`. All MVVM models should be stored directly inside the `tableViewData` array.
- The only time its acceptable to create another array, is when managing visible/hidden cells or filtering cells based on search queries.
- When fetching data from the network and displaying each item in a cell, it makes sense for `UITableViewCellModel` instances to take in the raw network model as its property or one of its properties directly. This can enable functionality later on, by allowing taps to trigger additional network calls, fetching more data beyond a summary. For example:

```Swift
struct ArchiveProjectCellModel: UITableViewCellModel {
	let cell: UITableViewCellMVVM.Type = ArchiveProjectCell.self
	let summary: ArchiveProjectSummary
}
```
- When creating new ViewModels, simply default `tableViewData` to an empty array like this `var tableViewData: [UITableViewSectionModel] = []`. There is no need to fill it with empty definitions that get replaced later. `tableViewData` should only be defaulted to a non-empty array, when the data is offline/static, or implementing a loading state that requires multiple cells
- The ViewController should avoid accessing Service classes or Stores directly (where possible). ViewModels should abstract away all of this logic. For example: A screen where a badge icon is displayed on a button in the navigation bar. The viewModel should be responsible for fetching this data, calculating the number, and exposing an optional Int/String. The viewControllers logic should then simply be `if let value` show the badge icon, else remove it.


### Observing Changes

- Each ViewModel will be annotated with `@Observable`, this means Controllers that use the ViewModel don't need to create any logic to be notified of changes to the model. Controllers just need to override the `updateProperties` method, and it will be called when needed.
- For example:

```Swift
override func viewDidLoad() {
	Task {
		_ = await viewModel.load()
	}
}
	
override func updateProperties() {
	super.updateProperties()
		
	self.profileNameLabel = self.viewModel.profileName
}
```


### Parallel requests

- When triggering multiple networking requests, examine first if they are dependent on each other. If they are not doing this:

```Swift
async let capturesResponse: [Capture] = NetworkingService.shared.request(Requests.getCaptures())
async let projectsResponse: [Project] = NetworkingService.shared.request(Requests.getProjects())
```

Means the second request will not start until the first has completed. But here there is no reason we can't parallel both at the same time, like this:

```Swift
let (loadedCaptures, loadedProjects) = try await (capturesResponse, projectsResponse)
captures = loadedCaptures.sorted { $0.createdAt > $1.createdAt }
projects = loadedProjects
```

This will only work in situations where the requests are not dependent on each other. For example you may first need a projectId in order to fetch the captures for that project. In which case they can not be parallel.


### Custom fonts or colors for tableView section header / footer

- MvvmKit provides an easy way to supply a tableView header or footer string and have it load as the section header or footer. If the project is using custom fonts or colors, the section header / footer requires these values be set in a particular way. Use the willDisplayHeaderView and willDisplayFooterView delegate methods to set the font and color of the header/footer text. For example:

```Swift
override func tableView(_ tableView: UITableView, willDisplayHeaderView view: UIView, forSection section: Int) {
    guard let header = view as? UITableViewHeaderFooterView else { return }
    header.textLabel?.textColor = UIColor.red
    header.textLabel?.font = UIFont.boldSystemFont(ofSize: 18)
}
```