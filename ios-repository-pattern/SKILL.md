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
- Each store should record the last date of a successful remote refresh.
- Each store should hold a var for a number of minutes (default to 15) that will be used to determine if the data is fresh or stale. If the data is stale, the store should fetch new data from the remote source and update its cache, before returning the cache to the caller.
- ViewModels should use the stores directly (if available) rather than using NetworkingService directly. ViewModels would only use NetworkingService for instances where there is no store required, like logging in, registering an account, performing an file upload, etc. The ViewModel would rely on stores for getting the users profile info, fetching a list of projects, fetching a list of collections for a project, etc.
- Each store should have a force refresh option to allow a caller to bypass the freshness check. This would be used in situations where the app has performed an upload and we know the data has changed, or the user performs a pull to refresh action on a tableView
- For a full example, see the reference folder `WorkspaceStore.md`
