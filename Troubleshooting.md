Solutions to common issues with M3U8Falcon.

## Installation Issues

### FFmpeg Not Found

**Problem:** Error message indicating FFmpeg is not found.

**Solution:**
```bash
# Install FFmpeg via Homebrew
brew install ffmpeg

# Verify installation
which ffmpeg
ffmpeg -version
```

If FFmpeg is installed in a custom location:

```swift
let config = DIConfiguration(ffmpegPath: "/custom/path/to/ffmpeg")
await M3U8Falcon.initialize(with: config)
```

### Swift Version Mismatch

**Problem:** Build fails due to Swift version incompatibility.

**Solution:**
- Ensure you have Swift 6.0 or later installed
- Check your Swift version: `swift --version`
- Update Xcode to the latest version

### Package Resolution Fails

**Problem:** Swift Package Manager can't resolve dependencies.

**Solution:**
```bash
# Clean build artifacts
rm -rf .build
rm Package.resolved

# Update dependencies
swift package update

# Resolve again
swift package resolve
```

## Download Issues

### Network Timeout

**Problem:** Downloads fail with timeout errors.

**Solution:**
```swift
// Increase timeout duration
let config = DIConfiguration(
    downloadTimeout: 300,  // 5 minutes
    resourceTimeout: 600   // 10 minutes
)
await M3U8Falcon.initialize(with: config)
```

### Concurrent Download Limit

**Problem:** Too many concurrent downloads causing failures.

**Solution:**
```swift
// Reduce concurrent downloads
let config = DIConfiguration(maxConcurrentDownloads: 10)
await M3U8Falcon.initialize(with: config)
```

### Invalid URL Error

**Problem:** "Invalid URL" error when downloading.

**Solution:**
- Verify the URL is correctly formatted
- Ensure it starts with `http://` or `https://`
- Check that the M3U8 file is accessible in a browser
- Use URL encoding for special characters

```swift
// URL encode if needed
let urlString = "https://example.com/video.m3u8"
guard let url = URL(string: urlString) else {
    print("Invalid URL")
    return
}
```

### Certificate Verification Failed

**Problem:** SSL certificate verification errors.

**Solution:**
- Ensure your system certificates are up to date
- Check the server's SSL certificate is valid
- Verify system date/time is correct

## Decryption Issues

### Invalid Decryption Key

**Problem:** Video fails to decrypt with custom key.

**Solution:**
- Ensure key is in hexadecimal format (32 characters for 128-bit AES)
- Remove any `0x` prefix or whitespace
- Verify both key AND IV are correct

```swift
// Clean the key
let cleanKey = key
    .trimmingCharacters(in: .whitespacesAndNewlines)
    .replacingOccurrences(of: "0x", with: "")
    .replacingOccurrences(of: "0X", with: "")
```

### Key URL Not Accessible

**Problem:** Can't download decryption key from URL in M3U8.

**Solution:**
- Check if the key URL is accessible
- Provide a custom key if needed:

```swift
try await M3U8Falcon.download(
    .web,
    url: videoURL,
    savedDirectory: outputDir,
    key: "your_hex_key_here"
)
```

## Performance Issues

### Slow Download Speed

**Problem:** Downloads are slower than expected.

**Solutions:**

1. **Increase concurrency:**
```swift
let config = DIConfiguration(maxConcurrentDownloads: 20)
await M3U8Falcon.initialize(with: config)
```

2. **Use performance-optimized config:**
```swift
await M3U8Falcon.initialize(with: .performanceOptimized())
```

3. **Check network connection speed**

4. **Verify server isn't rate-limiting**

### High Memory Usage

**Problem:** Application uses too much memory.

**Solutions:**

1. **Reduce concurrent downloads:**
```swift
let config = DIConfiguration(maxConcurrentDownloads: 5)
```

2. **Process smaller playlists**

3. **Monitor system resources**

### FFmpeg Processing Slow

**Problem:** Video combination takes too long.

**Solutions:**
- Ensure FFmpeg is using hardware acceleration if available
- Check available disk space
- Verify FFmpeg is up to date: `brew upgrade ffmpeg`

## File System Issues

### Permission Denied

**Problem:** Can't write to output directory.

**Solution:**
```bash
# Check directory permissions
ls -la ~/Downloads/

# Create directory if doesn't exist
mkdir -p ~/Downloads/videos/

# Fix permissions if needed
chmod 755 ~/Downloads/videos/
```

### Disk Space Error

**Problem:** Not enough disk space for download.

**Solution:**
- Check available space: `df -h`
- Clean up old downloads
- Change output directory to a drive with more space

```swift
let outputDir = URL(fileURLWithPath: "/Volumes/External/videos/")
```

### File Already Exists

**Problem:** Output file already exists.

**Solution:**
M3U8Falcon automatically appends `_1` to the filename if it exists. If you want to overwrite:

```bash
# Remove existing file first
rm ~/Downloads/my-video.mp4
```

## Parsing Issues

### Invalid M3U8 Format

**Problem:** Parser fails on M3U8 file.

**Solution:**
- Verify the M3U8 file format is valid
- Check if it's a master playlist (not yet fully supported)
- Manually inspect the M3U8 content

```swift
// Parse and inspect
let result = try await M3U8Falcon.parse(url: m3u8URL)
switch result {
case .media(let playlist):
    print("Segments: \(playlist.tags.mediaSegments.count)")
case .master:
    print("Master playlist - may need specific variant")
case .cancelled:
    print("Cancelled")
}
```

### Empty Playlist

**Problem:** M3U8 file has no segments.

**Solution:**
- Verify the M3U8 URL is correct
- Check if authentication is required
- Ensure the playlist isn't dynamically generated and expired

## CLI Issues

### Command Not Found

**Problem:** `m3u8-falcon` command not found.

**Solution:**
```bash
# Build and install
cd m3u8-falcon
swift build -c release
sudo cp .build/release/m3u8-falcon /usr/local/bin/

# Verify
which m3u8-falcon
m3u8-falcon --version
```

### CLI Crashes

**Problem:** CLI tool crashes unexpectedly.

**Solution:**
- Run with verbose mode to see detailed output: `-v`
- Check the error message
- Report the issue with crash details on GitHub

## Logging and Debugging

### Enable Verbose Logging

```swift
// Configure logger for debugging
Logger.configure(.verbose())

// Or development mode
Logger.configure(.development())
```

### CLI Verbose Mode

```bash
m3u8-falcon download https://example.com/video.m3u8 -v
```

### Custom Log Configuration

```swift
let logConfig = LoggerConfiguration(
    minimumLevel: .trace,
    includeTimestamps: true,
    includeCategories: true,
    includeEmoji: true,
    enableColors: true
)
Logger.configure(logConfig)
```

## Getting More Help

If you're still experiencing issues:

1. **Check existing issues:** [GitHub Issues](https://github.com/ftitreefly/m3u8-falcon/issues)
2. **Ask in discussions:** [GitHub Discussions](https://github.com/ftitreefly/m3u8-falcon/discussions)
3. **Review documentation:** [User Guide](User-Guide)
4. **Report a bug:** Open a new issue with:
   - M3U8Falcon version
   - macOS version
   - Swift version
   - Complete error message
   - Steps to reproduce
   - Sample M3U8 URL (if possible)

## See Also

- **[FAQ](FAQ)** - Common questions
- **[Getting Started](Getting-Started)** - Installation guide
- **[Examples](Examples)** - Usage examples
- **[GitHub Issues](https://github.com/ftitreefly/m3u8-falcon/issues)** - Report bugs
