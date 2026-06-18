---
name: ios-networking-and-mocking
description: When creating a networking layer for an iOS app from scratch, use this skill to help get the correct structure and patterns in place, including a production friendly approach to mocking that avoids unnecessary mock versions of production code, and a plug and play system for stub JSON files.
---

# iOS Networking and Mocking

## Overview

When building a networking layer for an iOS app, one school of thought is to create mock versions of all the production service classes, and manually create mock instances of the models to pass around, and building mock data stores to manage them. This comes with a number of issues:

- We now have to maintain two versions of the services, spending time making sure we have adequetly leveraged or reprouced key business logic, risking our unit tests not actually testing the production code
- Models need to be created by hand for every new use case
- We end up shipping unnecessary code to production, and our production code is often litered with references/parameters only relevant to unit tests

A far greater approach is to instead mock URLSession, and have all networking code take in the session as a dependency (defaulted to URLSession.shared to avoid unnecessary referecnes in production), and have it intercept the endpoints to return the contents of a stubbed JSON file. This can be customised based off URL parameters, headers, or POST body attributes, to ensure different responses can be returned to simulate different types of users. This comes with many advantages:

- By using JSON stub files we can simply copy and paste a response from the backend, using test accounts, whenever the API is updated
- Our production code doesn't need to know about the mocks, as we can simply pass in the mock URLSession only when needed, e.g. inside unit tests
- We ensure that we test 100% of the production code without ever having to do any manual work building new service classes, everything just works out of the box, even as we add more endpoints and features to the app
- If we ever need to handle any unique cases, we still have the flexibility to run custom buisness logic inside the mock URLSession


### Networking Service

- First create a singleton class called `NetworkingService` that takes in no properties on its constructor. Any inital setup required, should be done in a `private init`.
- `NetworkingService` should have a public var for a urlSession defaults to the shared singelton. e.g. `public var urlSession: URLSession = .shared`.
- Create a struct inside the class called `RequestPayload` that takes in a full URL string, HTTP method, headers, an optional body, and a `Codable` compliant response type
- Create a async function called `request` that takes in a generic type conforming to `Codable`, a URL string, HTTP method, headers, and an optional body. This function will parse the URL string into a `URL` object, and run the request using the stored urlSession. If it encountrers an error it will throw the error up. Otherwise it will decode the response into the generic type and return it.
- Create a another async function as a healper called `request` that takes in a `RequestPayload` and uses this to call the other `request` function, returning the decoded response.
- The networkingService should not store a baseURL as it will likely be used to interact with many different backend. 
- In a seperate file called `Requests` create a static function for each endpoint that returns a `RequestPayload` with the correct full url, HTTP method, headers, and body. With any relevant parameters needed for each function (e.g. username, search query, page number, offset, etc). The url, http method, and any necessary headers should be handled and hardcoded by the function, not required to be passed in. This will be used to call the `request` function in the `NetworkingService` class.
- The Requests object should maintain a public static baseUrl string for each domain for reuse purposes. Example:

```Swift
enum Requests {
	static public let projectBaseURL = "https://domain.com/api/v1"
	
	static func getMe() -> NetworkingService.RequestPayload<Me> {
    NetworkingService.RequestPayload(url: "\(projectBaseURL)/me"), httpMethod: .get)
	}
}
```

- If the API requires authentication (username and password, or a token) this should be handled inside the `NetworkingService` class, and not required to be passed in by the caller. This can be done by storing the credentials in a secure location (e.g. Keychain) and adding them to the headers of each request automatically. Each request function in the `Requests` file should not require the caller to pass in any authentication information, it should be handled automatically by the `NetworkingService` class.
- The stored crednetials should be set by a seperate function in the `NetworkingService` class, that takes in the username and password, or token, and stores them in a secure location. This function should be called once when the user logs in, and the credentials should be used for all subsequent requests. This can also be used during unit tests to toggle between different users, by setting the credentials to different test accounts.
- Create an environment variable in the Xcode project called `MOCK_NETWORK` that is set to `true` when running unit tests and automated UI tests (e.g. XCUITests), and `false` otherwise. This will be used in the `AppDelegate` to swap the default urlSession to a mock version (described in the next section). Example:

```Swift
if ProcessInfo.processInfo.environment["MOCK_NETWORK"] == "true" {
	let configuration = URLSessionConfiguration.ephemeral
	configuration.protocolClasses = [MockURLProtocol.self]
	let session = URLSession(configuration: configuration)
			
	NetworkingService.shared.urlSession = session
}
```

- The `NetworkingService` class is a singleton that has stored properties. To ensure no issues, there must not be any stored references to networkService, that are passed around the code. All classes and methods should access the networking service directly with `NetworkingService.shared`
- The `MOCK_NETWORK` variable can also be initally set to `true` before the app is wired up to the API, to allow experimentation with debug builds. To do this edit the project scheme, and add the variable to the the run actions environment variables. This will ensure all launches of the app through Xcode will run in mock mode while the API isn't currently available.
- Projects with `SWIFT_DEFAULT_ACTOR_ISOLATION` = `MainActor` need explicit nonisolated handling for URLProtocol overrides and shared mock state. Check for other swift concurrency skills to help with this task if needed.


### Mock URLSession

- Create a class called `MockURLProtocol` that conforms to `URLProtocol`. This will be used to intercept requests made by the `NetworkingService` and return the contents of a stubbed JSON file instead of making a real network request.
- Create a hashable struct called `MockURLKey` that takes in a URL, HTTP method, headers, and an optional body. This will be used as the key for the `stubbedEndpoints` dictionary to ensure that we can return different responses for the same endpoint based on different parameters.
- Create a struct called `StubbedResponse` that contains an optional `String` called `jsonFilePath`, and an optional `HTTPURLResponse` object called `response`
- Create a static variable called `stubbedEndpoints` that is a dictionary of `MockURLKey` as the key and `StubbedResponse` as the value. This will be used to store the stubbed responses for each endpoint.
- As each request comes in, the `MockURLProtocol` will check the URL, HTTP method, headers, and body against the `stubbedEndpoints` dictionary to find a matching `StubbedResponse`. 
  - If a match is found, and the `jsonFilePath` is present, take the path and append that onto the location of the folder containing the Stubbed JSON files. This will enable us to have subdirectories in the stubbed json folder, so we can have one folder per user or user type.
  - Then extract the JSON, convert it to `Data` and return it and the and `response` from the `StubbedResponse`.
  - If a match is found but the `jsonFilePath` is not present, the response is likley an error, just return the response and an empty payload.
  - If no match is found, it will return a 404 response with an empty payload. This allows us to easily simulate different responses for different endpoints and parameters by simply adding entries to the `stubbedEndpoints` dictionary.
  - Body-exact stub matching is brittle for dynamic POSTs, so the mock should supports exact matching first, then body/header-agnostic fallback matching.
- Create another file called `MockConstants` that will contain a static dictionary of `MockURLKey` as the key and `StubbedResponse` as the value, called `stubbedEndpoints`.
- `MockConstants` should not contain its own baseURL. It is essential to reuse the baseURLs found inside the REquests object. Example: 

```Swift
static var stubbedEndpoints: [MockURLKey: StubbedResponse] {
		let folder = users["ExistingUser"]?.jsonFolder ?? "ExistingUser"
		
		return [
			key("\(Requests.projectBaseURL)/me", method: .get): StubbedResponse(jsonFilePath: "\(folder)/me.json"),
		]
	}
	
	private static func key(_ url: String, method: HTTPMethod) -> MockURLKey {
		return MockURLKey(url: URL(string: url) ?? URL(filePath: "/tmp"), httpMethod: method.rawValue)
	}
```

- `MockConstants` should have a static dictionary containing fake credentials for each type of mock user as a single source of truth that can be referred to by developers later on. E.g. `let users = ["newUser": (username: "newUser", password: "password", token: "auth_token_new_user"), "existingUser": (username: "existingUser", password: "password", token: "auth_token_existing_user"), "powerUser": (username: "powerUser", password: "password", token: "auth_token_power_user")]`
- Inside the `AppDelegate` when setting the `NetworkingService` to use the `MockURLProtocol`, we will set the `stubbedEndpoints` variable in the `MockURLProtocol` to the value of the `stubbedEndpoints` dictionary in the `MockConstants` file. This allows us to keep all of our stubbed responses in one place, and easily update them as needed without having to change any code in the `MockURLProtocol` or `NetworkingService` classes.
- `URLProtocol` often receives POST bodies as httpBodyStream, not httpBody. Make sure `MockURLKey` handles both cases with 2 different `init`'s
- For an example, see this skills references folder for a file named `MockURLProtocol`


### Stub JSON Files

- Stub files should be placed in a folder called `StubbedJSON` and placed inside the unit test target only, so they are not included in the production build.
- To enable developers to use these while in development to test UI, or while running automated UI tests (e.g. XCUITest), instead add a "Run script" build phase to the main target that copies the `StubbedJSON` folder into the app bundle, but only when `$CONFIGURATION == "Debug"`. Here is the exact script to use:

```
if [ "$CONFIGURATION" = "Debug" ]; then
	mkdir -p "${TARGET_BUILD_DIR}/${UNLOCALIZED_RESOURCES_FOLDER_PATH}/StubbedJSON/"
	cp -r "${SRCROOT}/${PROJECT_NAME}Tests/StubbedJSON/" "${TARGET_BUILD_DIR}/${UNLOCALIZED_RESOURCES_FOLDER_PATH}/StubbedJSON/"
fi
```

This will copy the entire contents of the StubbedJSON folder. Do not supply an inputList or an outputList for the script phase as this will grow massively over time. Instead leave the script on its own and instead disbale "User Script Sandboxing" for the main target. This will give the script permission to touch entire folders without a list
- The setting "User Script Sandboxing" can be found in the project build settings
- Stub files should cover a variety of use cases and different users. For example, a new user with no data, a user with some data, and a user with a lot of data. The `StubbedJSON` folder should be broken up into subfolders, one for each type of user, e.g. "NewUser", "ExistingUser", "PowerUser", etc. The number and name of the folders should match the keys in the `users` dictionary in the `MockConstants` file.
- The credentials in `MockConstants` will be used to determine which stubbed JSON files to return for each request, based on the user that is logged in. With the `stubbedEndpoints` dictionary in the `MockConstants` file containing the correct subdirectory and file name, based on the request. 
- Example: 
  - If a POST request contains an authentication header containing the token for the "NewUser", and the request is for the endpoint "/api/v1/user/profile", then the `stubbedEndpoints` dictionary will contain an entry for that endpoint with the `jsonFilePath` set to "NewUser/profile.json". The `MockURLProtocol` will then load that file and return it as the response.
  - If a POST request contains an authentication header containing the token for the "ExistingUser", and the request is for the endpoint "/api/v1/user/profile", then the `stubbedEndpoints` dictionary will contain an entry for that endpoint with the `jsonFilePath` set to "ExistingUser/profile.json". The `MockURLProtocol` will then load that file and return it as the response.
  - and so on for each user type and endpoint. This allows us to easily simulate different responses for different users and endpoints, without having to write any additional code or create any additional mock classes.

