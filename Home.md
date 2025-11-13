# Welcome to M3U8Falcon Wiki

M3U8Falcon is a high-performance Swift library and CLI tool for downloading, parsing, and processing M3U8 video files.

## 🚀 Quick Links

- **[Getting Started](Getting-Started)** - Installation and first steps
- **[User Guide](User-Guide)** - Complete usage guide
- **[API Documentation](API-Documentation)** - Detailed API reference
- **[CLI Reference](CLI-Reference)** - Command-line tool documentation
- **[Examples](Examples)** - Code examples and use cases
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions

## 📦 Installation

### Swift Package Manager

```swift
dependencies: [
    .package(url: "https://github.com/ftitreefly/m3u8-falcon.git", from: "1.0.0")
]
```

### Requirements

- macOS 12.0+
- Swift 6.0+
- FFmpeg (for video processing)

## ✨ Features

- 🚀 **Swift 6+** with strict concurrency checking
- 🔄 **Concurrent downloads** - up to 20 simultaneous tasks
- 🎬 **FFmpeg integration** for video processing
- 🔐 **Encrypted M3U8 support** with custom key/IV
- 💻 **CLI tool** for command-line usage
- 📚 **Comprehensive documentation** in English and Chinese

## 📖 Quick Start

```swift
import M3U8Falcon

// Initialize
await M3U8Falcon.initialize()

// Download a video
try await M3U8Falcon.download(
    .web,
    url: URL(string: "https://example.com/video.m3u8")!,
    savedDirectory: URL(fileURLWithPath: "~/Downloads/"),
    name: "my-video",
    verbose: true
)
```

## 🔗 External Resources

- **GitHub Repository**: https://github.com/ftitreefly/m3u8-falcon
- **Documentation**: [Docs folder](https://github.com/ftitreefly/m3u8-falcon/tree/main/Docs)
- **Issues**: [Report a bug](https://github.com/ftitreefly/m3u8-falcon/issues)
- **Discussions**: [Ask questions](https://github.com/ftitreefly/m3u8-falcon/discussions)

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/ftitreefly/m3u8-falcon/blob/main/Docs/DEVELOPER_GUIDE.md).

## 📄 License

M3U8Falcon is available under the MIT license. See [LICENSE](https://github.com/ftitreefly/m3u8-falcon/blob/main/LICENSE) for details.

