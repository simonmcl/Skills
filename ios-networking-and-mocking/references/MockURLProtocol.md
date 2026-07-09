Example MockURLProtocol.swift

```Swift
import Foundation

struct MockURLKey: nonisolated Hashable, Sendable {
	
	let url: URL
	let httpMethod: String
	let headers: [String: String]
	let body: Data?
	
	nonisolated init(url: URL, httpMethod: String, headers: [String: String] = [:], body: Data? = nil) {
		self.url = url
		self.httpMethod = httpMethod
		self.headers = headers
		self.body = body
	}
	
	nonisolated init(request: URLRequest) {
		self.init(
			url: request.url ?? URL(filePath: "/tmp/mock-request"),
			httpMethod: request.httpMethod ?? HTTPMethod.get.rawValue,
			headers: request.allHTTPHeaderFields ?? [:],
			body: Self.bodyData(from: request)
		)
	}
	
	nonisolated private static func bodyData(from request: URLRequest) -> Data? {
		if let httpBody = request.httpBody {
			return httpBody
		}
		
		guard let bodyStream = request.httpBodyStream else {
			return nil
		}
		
		bodyStream.open()
		defer {
			bodyStream.close()
		}
		
		var data = Data()
		let bufferSize = 1_024
		let buffer = UnsafeMutablePointer<UInt8>.allocate(capacity: bufferSize)
		defer {
			buffer.deallocate()
		}
		
		while bodyStream.hasBytesAvailable {
			let bytesRead = bodyStream.read(buffer, maxLength: bufferSize)
			if bytesRead > 0 {
				data.append(buffer, count: bytesRead)
			} else {
				break
			}
		}
		
		return data.isEmpty ? nil : data
	}
	
	nonisolated static func == (lhs: MockURLKey, rhs: MockURLKey) -> Bool {
		lhs.url == rhs.url
			&& lhs.httpMethod == rhs.httpMethod
			&& lhs.normalizedHeaders == rhs.normalizedHeaders
			&& lhs.body == rhs.body
	}
	
	nonisolated func hash(into hasher: inout Hasher) {
		hasher.combine(url)
		hasher.combine(httpMethod)
		for header in normalizedHeaders.sorted(by: { $0.key < $1.key }) {
			hasher.combine(header.key)
			hasher.combine(header.value)
		}
		hasher.combine(body)
	}
	
	nonisolated private var normalizedHeaders: [String: String] {
		Dictionary(uniqueKeysWithValues: headers.map { ($0.key.lowercased(), $0.value) })
	}
}

struct StubbedResponse: Sendable {
	let jsonFilePath: String?
	let httpResponse: HTTPURLResponse?
	
	init(jsonFilePath: String? = nil, httpResponse: HTTPURLResponse? = nil) {
		self.jsonFilePath = jsonFilePath
		self.httpResponse = httpResponse
	}
}

final class MockURLProtocol: URLProtocol, @unchecked Sendable {
	nonisolated(unsafe) static var stubbedEndpoints: [MockURLKey: StubbedResponse] = [:]
	nonisolated(unsafe) static var requestedKeys: [MockURLKey] = []
	nonisolated private static let lock = NSLock()
	
	nonisolated override init(request: URLRequest, cachedResponse: CachedURLResponse?, client: (any URLProtocolClient)?) {
		super.init(request: request, cachedResponse: cachedResponse, client: client)
	}
	
	nonisolated override class func canInit(with request: URLRequest) -> Bool {
		true
	}
	
	nonisolated override class func canonicalRequest(for request: URLRequest) -> URLRequest {
		request
	}
	
	nonisolated override func startLoading() {
		let key = MockURLKey(request: request)
		Self.lock.withLock {
			Self.requestedKeys.append(key)
		}
		
		let stub = Self.stubbedResponse(for: key)
		let response = stub?.httpResponse ?? HTTPURLResponse(
			url: key.url,
			statusCode: stub == nil ? 404 : 200,
			httpVersion: nil,
			headerFields: ["Content-Type": "application/json"]
		)
		
		guard let response else {
			client?.urlProtocol(self, didFailWithError: NetworkingError.invalidResponse)
			return
		}
		
		client?.urlProtocol(self, didReceive: response, cacheStoragePolicy: .notAllowed)
		
		do {
			let data = try data(for: stub)
			if !data.isEmpty {
				client?.urlProtocol(self, didLoad: data)
			}
			client?.urlProtocolDidFinishLoading(self)
		} catch {
			client?.urlProtocol(self, didFailWithError: error)
		}
	}
	
	nonisolated override func stopLoading() {}
	
	nonisolated static func reset() {
		lock.withLock {
			stubbedEndpoints = [:]
			requestedKeys = []
		}
	}
	
	nonisolated static func setStubbedEndpoints(_ endpoints: [MockURLKey: StubbedResponse]) {
		lock.withLock {
			stubbedEndpoints = endpoints
		}
	}
	
	nonisolated static func requestedKeysSnapshot() -> [MockURLKey] {
		lock.withLock {
			requestedKeys
		}
	}
	
	nonisolated private static func stubbedResponse(for key: MockURLKey) -> StubbedResponse? {
		lock.withLock {
			if let exactMatch = stubbedEndpoints[key] {
				return exactMatch
			}
			
			let bodyAgnosticKey = MockURLKey(url: key.url, httpMethod: key.httpMethod, headers: key.headers, body: nil)
			if let bodyAgnosticMatch = stubbedEndpoints[bodyAgnosticKey] {
				return bodyAgnosticMatch
			}
			
			let headerAgnosticKey = MockURLKey(url: key.url, httpMethod: key.httpMethod, body: key.body)
			if let headerAgnosticMatch = stubbedEndpoints[headerAgnosticKey] {
				return headerAgnosticMatch
			}
			
			return stubbedEndpoints[MockURLKey(url: key.url, httpMethod: key.httpMethod)]
		}
	}
	
	nonisolated private func data(for stub: StubbedResponse?) throws -> Data {
		guard let jsonFilePath = stub?.jsonFilePath else {
			return Data()
		}
		
		let bundles = [Bundle.main, Bundle(for: MockURLProtocol.self)] + Bundle.allBundles + Bundle.allFrameworks
		guard let fileURL = bundles.lazy.compactMap({ bundle in
			bundle.url(forResource: "StubbedJSON/\(jsonFilePath)", withExtension: nil)
		}).first else {
			throw CocoaError(.fileNoSuchFile)
		}
		
		return try Data(contentsOf: fileURL)
	}
}
```
