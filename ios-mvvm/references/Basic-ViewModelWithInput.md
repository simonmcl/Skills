An example of a ViewModel the takes an input. In this example the ViewModel keeps track of an `Int` called `count`, but each user in the system adds a different value when the function `load()` is called. When using `ViewModelWithInput` we must create out own inner struct like `Profile` in the below example, and mark it as the typealias of `ViewModelInput`. The `load()` func will then take this type as the `input parameter`.

Then every call to `load()` sets the `isLoading` state to true, simulates a network call by adding a delay, and then increments the `count` variable differently based on the username passed in. When finished `isLoading` is set back to false, and the function returns true to denote no issues running the logic.

```Swift
@MainActor
@Observable
class ViewModelInputTest: ViewModelWithInput {

	struct Profile: Codable	{
		let username: String
	}

	typealias ViewModelInput = Profile

	var isLoading: Bool
	var error: (any Error)?

	var count: Int = 0

	init() {
		// Open to each implementation to decide if loading behaviour (Activity animation, skeleton tableview, etc) is displayed automatically on view init, until .load() is called
		isLoading = true
	}

	func load(withInput input: Profile) async -> Bool {
		isLoading = true

		try? await Task.sleep(for: .seconds(3)) // 3 second delay to simulate network

		if input.username == "john_doe" {
			count += 1

		} else {
			count += 5
		}

		isLoading = false

		return true
	}
}
```
