Example store to fetch the current workspace and store its info

```Swift
import Foundation
import Observation

@MainActor
@Observable
final class WorkspaceStore {
	enum StoreError: LocalizedError, Equatable {
		case noAvailableWorkspace

		var errorDescription: String? {
			switch self {
			case .noAvailableWorkspace:
				return "No workspace is available for this account."
			}
		}
	}

	static let shared = WorkspaceStore()

	private(set) var workspaces: [Workspace] = []
	private(set) var lastSuccessfulResponseDate: Date?

	public var freshnessInterval: TimeInterval = 15 * 60
	private var requestTask: Task<[Workspace], any Error>?

	private init() {}

	func getWorkspaces(forceRefresh: Bool = false) async throws -> [Workspace] {
		if !forceRefresh, isFresh {
			return workspaces
		}

		if let requestTask {
			return try await requestTask.value
		}

		let requestTask = Task {
			let response = try await NetworkingService.shared.request(Requests.getWorkspaces())
			return response.workspaces
		}
		self.requestTask = requestTask

		do {
			let workspaces = try await requestTask.value
			self.workspaces = workspaces
			lastSuccessfulResponseDate = .now
			self.requestTask = nil
			return workspaces
		} catch {
			self.requestTask = nil
			throw error
		}
	}

	func getFirstWorkspace(forceRefresh: Bool = false) async throws -> Workspace {
		let workspaces = try await getWorkspaces(forceRefresh: forceRefresh)
		guard let workspace = workspaces.first else {
			throw StoreError.noAvailableWorkspace
		}
		return workspace
	}

	func clear() {
		requestTask?.cancel()
		requestTask = nil
		workspaces = []
		lastSuccessfulResponseDate = nil
	}

	private var isFresh: Bool {
		guard !workspaces.isEmpty, let lastSuccessfulResponseDate else {
			return false
		}

		return Date.now.timeIntervalSince(lastSuccessfulResponseDate) <= freshnessInterval
	}
}

```