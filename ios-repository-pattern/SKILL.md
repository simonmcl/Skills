---
name: ios-repository-pattern
description: A pattern to use when fetching remote data in an iOS app and providing a caching layer.
---

# iOS Repository Pattern

## Overview

The repository pattern involves creating "stores" that are responsible for fetching and caching a distinct piece or collection of data. Stores can also be used for local persistence to manage files or content created by the user. Each store will be responsible for fetching the data from the remote source (e.g. by using  NetworkingService and Requests from the ios-networking-and-mocking skill), and then caching it locally (e.g. by using CoreData, Realm, or even just in-memory). The store will then provide a single source of truth for the data, and will be responsible for keeping the data up-to-date. The store may also provide functionality to avoid hitting the server too frequently, by storing a date of the most recent refresh and only fetching new data if a certain amount of time has passed since the last refresh, e.g. 15 minutes.


### Stores

- Each large main concept should have its own store where it holds onto data in memory, and requests it automatically if empty. For example: `ProfileStore` fetching and storing a users profile, `ProjectStore` fetching and storing an array of projects, `CollectionStore` fetching and storing a dictionary of items where the key is a project id (from the ProjectStore) and the value is an array of "Collection" objects.
- Each store should be a singleton and should be responsible for fetching the data and holding it in memory, or persisting to disk if needed, or managing local persistence of files (e.g. FileStore, FileUploadStore, etc.)

- When a store is responsible for managing remote data, each one should:
  - Have a function to fetch the data from the remote source, and then cache it locally or hold it in memory.
  - Record the last date of a successful remote refresh.
  - Hold a var for a number of minutes (default to 15) that will be used to determine if the data is fresh or stale.
  - Have a function to request the current cached data, ignoring the freshness check. For example: If the user starts a form or multi-screen data capture flow, it might be inappropriate to show loading screens mid flow, to populate a dropdown of already cached data. In many situations, users may expect to simply see the data already cached and visible in the app, and not expecting constant requests to the backend to update data when nothing has changed.
  - Have a function to request data that will check the freshness and fetch from the remote source if the data is stale. For example: These could be used after the app has been in a background state for a period of time, and could be used to update the app data when the user returns.
  - Allow the freshness check to be bypassed by the caller, with a forceRefresh parameter. For example: if a user pulls to refresh a tableView, this should likely trigger a forceRefresh
  
- When a store is responsible for managing temporary files, each one should:
  - Store files in a dedicated folder in the devices documents directory.
  - Store a JSON dictionary in the documents directory recording any user created file metadata for each file (e.g. custom file name, selected project or collection to upload too, list of people to notify or invite, etc.)
  - Have a function to return the metadata without loading all the files, with an option to sort by oldest or latest.
  - Have a function to remove a file.
  - Have a function to clear the entire folder.

- ViewModels should use the stores directly (if available) rather than using NetworkingService directly. ViewModels would only use NetworkingService for instances where there is no store required, like logging in, registering an account, performing an file upload, etc. The ViewModel would rely on stores for getting the users profile info, fetching a list of projects, fetching a list of collections for a project, etc.
- Stores should use the `@Observable` annotation and leverage the `updateProperties` function where possible. 
- Stores should not implement Observable and custom `NotificationCenter` notifications as this will cause duplication. If a screen needs to handle multiple sources of data for example: displaying photos and videos from the system camera role, as well as failed uploads from an UploadStore, then:
  - The ViewModel should subscribe to the UploadStore via the `@Observable` functionality.
  - The ViewModel will update the `tableViewData` array as things change in the store.
  - The changes to `tableViewData` will automatically trigger an `updateProperties()` call to the viewController, where it can reload the tableView
  - The UIViewController should NOT subscribe to a notification, and then tell the ViewModel that the ViewModel's data has changed. The sole purpose of the ViewModel is to wrap up all this logic, and allow the UIViewController to solely rely on `updateProperties` to know when something has changed
- For a full example, see the reference folder `WorkspaceStore.md`
