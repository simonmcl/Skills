When using MvvmKit with `UITableView`s, first we need to mark each `UITableViewCell` as conforming to `UITableViewCellMVVM`. This requires each cell to define its own string reuse identifier with `staticIdentifier`. It then defines any properties/UI elements it needs to for its specific case, such as a `UILabel`. Then it implements `func setup(withModel model: UITableViewCellModel)` as shown below, casting the model to the specific type its expecting, and assigning the data as required.

```Swift
class ProfileCell: UITableViewCell, UITableViewCellMVVM {

	static var staticIdentifier: String = "ProfileCell"

	let label = UILabel()

	func setup(withModel model: UITableViewCellModel) {
		guard let model = model as? ProfileCellModel else { return }

		label.text = model.username
	}
}
```

The model will look something like the below, where a struct conforms to `UITableViewCellModel`, and lists the class of the `UITableViewCell` type, under the `cell` property.

```Swift
struct ProfileCellModel: UITableViewCellModel {
	let cell: UITableViewCellMVVM.Type = ProfileCell.self
	let username: String
}
```

Then the ViewModel will conform to `ViewModelWithTableView` if it takes no input, or `ViewModelWithTableViewWithInput`if it does. Both ways the ViewModel will create a property called `tableViewData` of type `[UITableViewSectionModel]`. Where the `load()` function will be responsible for populating the array.

```Swift
@MainActor
@Observable
class ProfileViewModel: ViewModelWithTableView {
	var isLoading: Bool
	var error: (any Error)?

	var tableViewData: [UITableViewSectionModel] = [.init(withHeader: nil, footer: nil, andCellModels: [])]

	init() {
		isLoading = true
	}

	func load() async -> Bool {
		try? await Task.sleep(for: .seconds(1)) // 1 second delay to simulate network

		tableViewData = [
			.init(withHeader: nil, footer: nil, andCellModels: [
				ProfileCellModel(username: "john_doe")
			])
		]

		isLoading = false
		return true
	}

	func registerExternalCells(for tableView: UITableView) {
		let externalCells = [ ProfileCell.self ]

		for cell in externalCells {
			tableView.register(cell.self, forCellReuseIdentifier: cell.staticIdentifier)
		}
	}
}

```

That array can then be used to automatically configure a `UITableView`, thanks to `MvvmKit`s automatic `UITableViewDataSource` logic. The controller simply needs to assign the variable to the tableViews property, like so:

```Swift
class ProfileViewController: UIViewController {
	let tableView: UITableView = UITableView()
	let viewModel = ProfileViewModel()

	override func viewDidLoad() {
		Task {
			viewModel.registerExternalCells(for: tableView)
			_ = await viewModel.load()
		}
	}

	override func updateProperties() {
		super.updateProperties()

		tableView.tableViewData = viewModel.tableViewData
		tableView.reloadData()
	}
}

```
