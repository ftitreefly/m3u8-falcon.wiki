# Getting Started with M3U8Falcon

This guide will help you get up and running with M3U8Falcon in just a few minutes.

## Installation

### Prerequisites

Before you begin, make sure you have:
- **macOS 12.0+**
- **Swift 6.0+**
- **FFmpeg** (required for video processing)

### Install FFmpeg

```bash
brew install ffmpeg
```

### Add to Your Project

#### Swift Package Manager

Add M3U8Falcon to your `Package.swift`:

```swift
// swift-tools-version: 6.0
import PackageDescription

let package = Package(
    name: "YourProject",
    platforms: [
        .macOS(.v12)
    ],
    dependencies: [
        .package(url: "https://github.com/ftitreefly/m3u8-falcon.git", from: "1.0.0")
    ],
    targets: [
        .target(
            name: "YourProject",
            dependencies: [
                .product(name: "M3U8Falcon", package: "m3u8-falcon")
            ]
        )
    ]
)
```

## Basic Usage

### 1. Import the Library

```swift
import M3U8Falcon
```

### 2. Initialize

```swift
await M3U8Falcon.initialize()
```

### 3. Download a Video

```swift
try await M3U8Falcon.download(
    .web,
    url: URL(string: "https://example.com/video.m3u8")!,
    savedDirectory: URL(fileURLWithPath: "~/Downloads/"),
    name: "my-video",
    verbose: true
)
```

## CLI Tool Usage

### Install CLI

```bash
cd m3u8-falcon
swift build -c release
cp .build/release/m3u8-falcon /usr/local/bin/
```

### Download a Video

```bash
m3u8-falcon download https://example.com/video.m3u8 --name my-video -v
```

### Extract M3U8 Links

```bash
m3u8-falcon extract "https://example.com/video-page"
```

### Get Tool Info

```bash
m3u8-falcon info
```

## Next Steps

- **[User Guide](User-Guide)** - Learn about all features
- **[API Documentation](API-Documentation)** - Explore the API
- **[Examples](Examples)** - See more code examples
- **[CLI Reference](CLI-Reference)** - Complete CLI documentation

## Getting Help

- **[FAQ](FAQ)** - Common questions
- **[Troubleshooting](Troubleshooting)** - Common issues
- **[GitHub Issues](https://github.com/ftitreefly/m3u8-falcon/issues)** - Report bugs
- **[Discussions](https://github.com/ftitreefly/m3u8-falcon/discussions)** - Ask questions
