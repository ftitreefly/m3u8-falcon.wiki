# Frequently Asked Questions

Common questions about M3U8Falcon.

## General Questions

### What is M3U8Falcon?

M3U8Falcon is a high-performance Swift library and CLI tool for downloading, parsing, and processing M3U8 (HLS) video files. It supports concurrent downloads, encrypted streams, and provides both a Swift library and command-line interface.

### What platforms are supported?

Currently, M3U8Falcon supports:
- macOS 12.0 and later

Future platform support is planned for iOS, tvOS, and Linux.

### Is FFmpeg required?

Yes, FFmpeg is required for video processing (combining segments). Install it with:

```bash
brew install ffmpeg
```

### What Swift version is required?

M3U8Falcon requires Swift 6.0 or later and uses strict concurrency checking.

## Installation

### How do I install M3U8Falcon?

**Via Swift Package Manager:**

```swift
dependencies: [
    .package(url: "https://github.com/ftitreefly/m3u8-falcon.git", from: "1.0.0")
]
```

**CLI Tool:**

```bash
cd m3u8-falcon
swift build -c release
cp .build/release/m3u8-falcon /usr/local/bin/
```

### Do I need to install any dependencies?

Besides FFmpeg, all dependencies are managed by Swift Package Manager:
- swift-argument-parser (for CLI)

## Usage

### How do I download an M3U8 video?

**Library:**
```swift
await M3U8Falcon.initialize()
try await M3U8Falcon.download(
    .web,
    url: URL(string: "https://example.com/video.m3u8")!,
    savedDirectory: URL(fileURLWithPath: "~/Downloads/"),
    name: "my-video"
)
```

**CLI:**
```bash
m3u8-falcon download https://example.com/video.m3u8 --name my-video
```

### How do I handle encrypted M3U8 streams?

Use the `key` and `iv` parameters:

```swift
try await M3U8Falcon.download(
    .web,
    url: encryptedURL,
    savedDirectory: outputDir,
    key: "0123456789abcdef0123456789abcdef",
    iv: "0123456789abcdef0123456789abcdef"
)
```

### Can I configure the number of concurrent downloads?

Yes, use `DIConfiguration`:

```swift
let config = DIConfiguration(
    maxConcurrentDownloads: 10,
    downloadTimeout: 120
)
await M3U8Falcon.initialize(with: config)
```

### Where are downloaded videos saved?

By default, videos are saved to `~/Downloads/`. You can specify a custom directory:

```swift
let outputDir = URL(fileURLWithPath: "/path/to/output/")
try await M3U8Falcon.download(.web, url: videoURL, savedDirectory: outputDir)
```

## Troubleshooting

### FFmpeg not found error

**Solution:**
```bash
# Install FFmpeg
brew install ffmpeg

# Verify installation
which ffmpeg

# If custom path needed
let config = DIConfiguration(ffmpegPath: "/custom/path/to/ffmpeg")
await M3U8Falcon.initialize(with: config)
```

### Network timeout errors

**Solution:**
```swift
// Increase timeout
let config = DIConfiguration(downloadTimeout: 300)
await M3U8Falcon.initialize(with: config)
```

### Memory issues with large playlists

**Solution:**
```swift
// Reduce concurrent downloads
let config = DIConfiguration(maxConcurrentDownloads: 5)
await M3U8Falcon.initialize(with: config)
```

### Decryption key errors

**Solution:**
- Ensure the key is in hexadecimal format (32 characters for 128-bit)
- Remove any `0x` prefix
- Verify the IV is also correct

## Features

### Does it support master playlists?

Currently, M3U8Falcon focuses on media playlists. Master playlist support is planned for a future release.

### Can I extract M3U8 links from web pages?

Yes, use the `extract` command:

```bash
m3u8-falcon extract "https://example.com/video-page"
```

Or programmatically:

```swift
let registry = DefaultM3U8ExtractorRegistry()
let links = try await registry.extractM3U8Links(from: url, options: .default)
```

### Can I create custom extractors?

Yes! Implement the `M3U8LinkExtractorProtocol`:

```swift
final class MyExtractor: M3U8LinkExtractorProtocol {
    // Implement required methods
}

let registry = DefaultM3U8ExtractorRegistry()
registry.registerExtractor(MyExtractor())
```

### Does it support HTTPS?

Yes, M3U8Falcon supports both HTTP and HTTPS URLs.

## Performance

### How many videos can I download simultaneously?

The default is 20 concurrent segment downloads per video. You can adjust this:

```swift
let config = DIConfiguration(maxConcurrentDownloads: 30)
```

### How can I optimize performance?

Use the performance-optimized configuration:

```swift
let config = DIConfiguration.performanceOptimized()
await M3U8Falcon.initialize(with: config)
```

## Development

### Can I contribute to M3U8Falcon?

Yes! See the [Developer Guide](https://github.com/ftitreefly/m3u8-falcon/blob/main/Docs/DEVELOPER_GUIDE.md) for contribution guidelines.

### How do I report bugs?

Open an issue on [GitHub Issues](https://github.com/ftitreefly/m3u8-falcon/issues).

### Where can I ask questions?

Use [GitHub Discussions](https://github.com/ftitreefly/m3u8-falcon/discussions) for questions and discussions.

## License

### What license is M3U8Falcon under?

M3U8Falcon is licensed under the MIT License. See [LICENSE](https://github.com/ftitreefly/m3u8-falcon/blob/main/LICENSE) for details.

### Can I use it in commercial projects?

Yes, the MIT License allows commercial use.

## See Also

- **[Getting Started](Getting-Started)** - Installation guide
- **[Troubleshooting](Troubleshooting)** - Detailed problem solving
- **[Examples](Examples)** - Code examples
- **[GitHub Issues](https://github.com/ftitreefly/m3u8-falcon/issues)** - Report bugs
