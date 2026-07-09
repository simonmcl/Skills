Example MockURLProtocol.swift

```Swift
import Foundation
import OSLog

final class NetworkingService {
	private nonisolated static let logger = Logger(
		subsystem: Bundle.main.bundleIdentifier ?? "SpaceTwo",
		category: "Networking"
	)
	
	struct RequestPayload<Response: Codable & Sendable>: Sendable {
		let url: String
		let httpMethod: HTTPMethod
		let headers: [String: String]
		let body: Data?
		
		init(
			url: String,
			httpMethod: HTTPMethod,
			headers: [String: String] = [:],
			body: Data? = nil
		) {
			self.url = url
			self.httpMethod = httpMethod
			self.headers = headers
			self.body = body
		}
	}
	
	static let shared = NetworkingService()
	
	public var urlSession: URLSession = .shared
	public var authTokenProvider: (any AuthTokenProvider)?
	
	private init() {}
	
	func encodedBody<Body: Encodable>(for body: Body) throws -> Data {
		let encoder = makeEncoder()
		return try encoder.encode(body)
	}
	
	func request<Response: Codable & Sendable>(
		_ responseType: Response.Type = Response.self,
		url urlString: String,
		httpMethod: HTTPMethod,
		headers: [String: String] = [:],
		body: Data? = nil
	) async throws -> Response {
		let urlSession = urlSession
		let authorizationToken: String?
		var responseData: Data?
		var statusCode: Int?

		do {
			authorizationToken = try await authTokenProvider?.authToken()
		} catch {
			Self.logError(error, statusCode: nil, url: urlString, responseData: nil)
			throw error
		}
		
		do {
			let (request, authTokenWasAdded) = try Self.makeRequest(
				urlString: urlString,
				httpMethod: httpMethod,
				headers: headers,
				body: body,
				authorizationToken: authorizationToken
			)
			Self.logRequest(request, authTokenWasAdded: authTokenWasAdded)

			let (data, response) = try await urlSession.data(for: request)
			responseData = data

			guard let httpResponse = response as? HTTPURLResponse else {
				throw NetworkingError.invalidResponse
			}
			statusCode = httpResponse.statusCode

			guard (200..<300).contains(httpResponse.statusCode) else {
				throw NetworkingError.invalidStatusCode(httpResponse.statusCode)
			}

			let decodedResponse = try await NetworkJSONDecoder.decode(Response.self, from: data)
			Self.logSuccess(url: urlString, responseData: data)
			return decodedResponse
		} catch {
			Self.logError(
				error,
				statusCode: statusCode,
				url: urlString,
				responseData: responseData
			)
			throw error
		}
	}
	
	func request<Response: Codable & Sendable>(_ payload: RequestPayload<Response>) async throws -> Response {
		try await request(
			Response.self,
			url: payload.url,
			httpMethod: payload.httpMethod,
			headers: payload.headers,
			body: payload.body
		)
	}
	
	private func makeEncoder() -> JSONEncoder {
		let encoder = JSONEncoder()
		encoder.dateEncodingStrategy = .iso8601
		return encoder
	}

	private nonisolated static func makeRequest(
		urlString: String,
		httpMethod: HTTPMethod,
		headers: [String: String],
		body: Data?,
		authorizationToken: String?
	) throws -> (request: URLRequest, authTokenWasAdded: Bool) {
		guard let url = URL(string: urlString) else {
			throw NetworkingError.invalidURL
		}

		var request = URLRequest(url: url)
		request.httpMethod = httpMethod.rawValue
		request.httpBody = body

		headers.forEach { key, value in
			request.setValue(value, forHTTPHeaderField: key)
		}

		if body != nil, request.value(forHTTPHeaderField: "Content-Type") == nil {
			request.setValue("application/json", forHTTPHeaderField: "Content-Type")
		}

		if let token = authorizationToken, request.value(forHTTPHeaderField: "Authorization") == nil {
			request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
			return (request, true)
		}

		return (request, false)
	}

	private nonisolated static func logRequest(
		_ request: URLRequest,
		authTokenWasAdded: Bool
	) {
		let url = request.url?.absoluteString ?? "<invalid URL>"
		let body = utf8String(from: request.httpBody, emptyValue: "<no body>")
		logger.info("Request URL: \(url, privacy: .public)")
		logger.info("Request body: \(body, privacy: .public)")
		logger.info("Auth token added: \(authTokenWasAdded, privacy: .public)")
	}

	private nonisolated static func logSuccess(url: String, responseData: Data) {
		let response = utf8String(from: responseData, emptyValue: "")
		logger.info("Success \(url, privacy: .public)")
		logger.info("Response: \(response, privacy: .public)")
	}

	private nonisolated static func logError(
		_ error: any Error,
		statusCode: Int?,
		url: String,
		responseData: Data?
	) {
		let errorType = String(reflecting: type(of: error))
		let errorDescription: String

		if let statusCode {
			errorDescription = "HTTP \(statusCode) - \(errorType)"
		} else {
			errorDescription = "\(errorType) - \(error.localizedDescription)"
		}

		let response = utf8String(from: responseData, emptyValue: "<no API response>")
		logger.error("Error: \(errorDescription, privacy: .public)")
		logger.error("URL: \(url, privacy: .public)")
		logger.error("API response: \(response, privacy: .public)")
	}

	private nonisolated static func utf8String(from data: Data?, emptyValue: String) -> String {
		guard let data, !data.isEmpty else {
			return emptyValue
		}

		return String(data: data, encoding: .utf8) ?? "<non-UTF8 data>"
	}
}

enum HTTPMethod: String, Sendable {
	case get = "GET"
	case post = "POST"
	case put = "PUT"
	case delete = "DELETE"
}

enum NetworkingError: Error, Equatable {
	case invalidResponse
	case invalidURL
	case invalidStatusCode(Int)
}

protocol AuthTokenProvider: Sendable {
	func authToken() async throws -> String?
}

private nonisolated enum NetworkJSONDecoder {
	@concurrent
	static func decode<Response: Decodable & Sendable>(
		_ responseType: Response.Type,
		from data: Data
	) async throws -> Response {
		let decoder = JSONDecoder()
		decoder.dateDecodingStrategy = .iso8601
		return try decoder.decode(Response.self, from: data)
	}
}
```