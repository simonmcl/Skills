An example of a ViewModel built to keep track of an `Int` called `count`. Every call to `load()` sets the `isLoading` state to true, simulates a network call by adding a delay, and then increments the `count` variable. When finished `isLoading` is set back to false, and the function returns true to denote no issues running the logic.

```Swift
@MainActor
@Observable
class ViewModelTest: ViewModel {
	var isLoading: Bool
	var error: (any Error)?

	var count: Int = 0

	init() {
		// Open to each implementation to decide if loading behaviour (Activity animation, skeleton tableview, etc) is displayed automatically on view init, until .load() is called
		isLoading = true
	}

	func load() async -> Bool {
		isLoading = true

		try? await Task.sleep(for: .seconds(3)) // 3 second delay to simulate network
		count += 1
		isLoading = false

		return true
	}
}
```
