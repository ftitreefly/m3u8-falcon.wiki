Practical examples of using M3U8Falcon in various scenarios.

## Basic Usage

### Simple Video Download

```swift
import M3U8Falcon

// Initialize
await M3U8Falcon.initialize()

// Download
try await M3U8Falcon.download(
    .web,
    url: URL(string: "https://example.com/video.m3u8")!,
    savedDirectory: URL(fileURLWithPath: "~/Downloads/"),
    name: "my-video"
)

print("✅ Download complete!")
```

### Download with Verbose Output

```swift
try await M3U8Falcon.download(
    .web,
    url: videoURL,
    savedDirectory: outputDir,
    name: "my-video",
    verbose: true  // Enable detailed logging
)
```

## Encrypted Videos

### Download with Custom Decryption Key

```swift
try await M3U8Falcon.download(
    .web,
    url: URL(string: "https://example.com/encrypted.m3u8")!,
    savedDirectory: URL(fileURLWithPath: "~/Downloads/"),
    name: "encrypted-video",
    key: "0123456789abcdef0123456789abcdef",
    iv: "0123456789abcdef0123456789abcdef"
)
```

### Using Configuration for Default Key

```swift
let config = DIConfiguration(
    key: "0123456789abcdef0123456789abcdef",
    iv: "0123456789abcdef0123456789abcdef"
)

await M3U8Falcon.initialize(with: config)

try await M3U8Falcon.download(
    .web,
    url: encryptedURL,
    savedDirectory: outputDir,
    name: "video"
)
```

## Advanced Configuration

### Custom FFmpeg Path

```swift
let config = DIConfiguration(
    ffmpegPath: "/custom/path/to/ffmpeg",
    maxConcurrentDownloads: 10,
    downloadTimeout: 120
)

await M3U8Falcon.initialize(with: config)
```

### Performance Optimization

```swift
let config = DIConfiguration.performanceOptimized()
await M3U8Falcon.initialize(with: config)

// Download with optimized settings
try await M3U8Falcon.download(.web, url: videoURL, savedDirectory: outputDir)
```

## Parsing M3U8 Files

### Parse and Inspect

```swift
let result = try await M3U8Falcon.parse(
    url: URL(string: "https://example.com/video.m3u8")!
)

switch result {
case .master(let masterPlaylist):
    print("Master playlist with \(masterPlaylist.tags.streamTags.count) streams")
    
case .media(let mediaPlaylist):
    print("Media playlist with \(mediaPlaylist.tags.mediaSegments.count) segments")
    
case .cancelled:
    print("Parsing was cancelled")
}
```

### Parse Local File

```swift
let localURL = URL(fileURLWithPath: "/path/to/playlist.m3u8")
let result = try await M3U8Falcon.parse(
    url: localURL,
    method: .local
)
```

## Error Handling

### Comprehensive Error Handling

```swift
do {
    try await M3U8Falcon.download(.web, url: videoURL, savedDirectory: outputDir)
} catch let error as FileSystemError {
    print("File system error: \(error.message)")
} catch let error as NetworkError {
    print("Network error: \(error.message)")
} catch let error as ParsingError {
    print("Parsing error: \(error.message)")
} catch {
    print("Unexpected error: \(error)")
}
```

## Custom Logging

### Configure Logger

```swift
// Production mode (minimal logging)
Logger.configure(.production())

// Development mode (detailed logging)
Logger.configure(.development())

// Verbose mode (maximum logging)
Logger.configure(.verbose())

// Custom configuration
let logConfig = LoggerConfiguration(
    minimumLevel: .debug,
    includeTimestamps: true,
    includeCategories: true,
    includeEmoji: true,
    enableColors: true
)
Logger.configure(logConfig)
```

## M3U8 Link Extraction

### Create Custom Extractor

```swift
final class CustomExtractor: M3U8LinkExtractorProtocol {
    func extractM3U8Links(from url: URL, options: LinkExtractionOptions) async throws -> [M3U8Link] {
        // Download page
        let (data, _) = try await URLSession.shared.data(from: url)
        guard let html = String(data: data, encoding: .utf8) else {
            return []
        }
        
        // Extract links (custom logic)
        var links: [M3U8Link] = []
        // ... your extraction logic
        return links
    }
    
    func getSupportedDomains() -> [String] {
        return ["example.com"]
    }
    
    func getExtractorInfo() -> ExtractorInfo {
        return ExtractorInfo(
            name: "Custom Extractor",
            version: "1.0.0",
            supportedDomains: getSupportedDomains(),
            capabilities: [.directLinks]
        )
    }
    
    func canHandle(url: URL) -> Bool {
        return url.host?.contains("example.com") ?? false
    }
}
```

### Use Custom Extractor

```swift
let registry = DefaultM3U8ExtractorRegistry()
registry.registerExtractor(CustomExtractor())

let links = try await registry.extractM3U8Links(
    from: URL(string: "https://example.com/video-page")!,
    options: .default
)

for link in links {
    print("Found: \(link.name) - \(link.url)")
}
```

## CLI Examples

### Basic Download

```bash
m3u8-falcon download https://example.com/video.m3u8
```

### Download with Options

```bash
m3u8-falcon download https://example.com/video.m3u8 \
  --name my-video \
  --verbose
```

### Extract Links

```bash
m3u8-falcon extract "https://example.com/video-page"
```

### Encrypted Video via CLI

```bash
m3u8-falcon download https://example.com/encrypted.m3u8 \
  --key 0123456789abcdef0123456789abcdef \
  --iv 0123456789abcdef0123456789abcdef \
  --name encrypted-video \
  -v
```

## See Also

- **[Getting Started](Getting-Started)** - Installation guide
- **[User Guide](User-Guide)** - Complete documentation
- **[API Documentation](API-Documentation)** - API reference
- **[CLI Reference](CLI-Reference)** - CLI documentation
