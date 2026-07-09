Example 1 - force refresh:

Many apps will contain a caching layer to avoid hitting a server too frequently. With such logic in place, if a users pulls to refresh a screen, they are doing so to force an update and then the caching layer will need to be ignored, and fresh data from the server fetched.

Rather than creating two separate functions `load()` and `refresh()` on the viewModel, we should follow the MvvmKit guidelines of making each viewModel explicit about its functionality from a single entrypoint. So we would then use the protocol `ViewModelWithInput` instead, and define an options struct that allows the caller to pass in a forceRefresh flag. Example:

```Swift
@MainActor
@Observable
class ViewModelInputTest: ViewModelWithInput {

	struct Options: Codable	{
		let forceRefresh: Bool
	}

	typealias ViewModelInput = Options

	var isLoading: Bool
	var error: (any Error)? = nil
	
	var username: String? = nil

	init() {
		// Open to each implementation to decide if loading behaviour (Activity animation, skeleton tableview, etc) is displayed automatically on view init, until .load() is called
		isLoading = true
	}

	func load(withInput input: Options) async -> Bool {
		if input.forceRefresh {
			isLoading = true
			await ProfileStore.fetch()
			isLoading = false
		}
		
		username = ProfileStore.shared.username
		
		return true
	}
}
```

Here any caller will look for the default `load()` function, and see that it contains a list of options, which explicitly state each piece of functionality. Otherwise, with separate `load()` and `refresh()` functions, the caller will have to examine the structure of each viewModel to understand its core functionality




Example 2 - Unique logic based on username:

In this example the ViewModel keeps track of an `Int` called `count`, but each user in the system adds a different value when the function `load()` is called. When using `ViewModelWithInput` we must create our own inner struct like `Profile` in the below example, and mark it as the typealias of `ViewModelInput`. The `load()` func will then take this type as the `input parameter`.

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
