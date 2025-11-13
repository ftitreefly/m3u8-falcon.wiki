Complete reference for the M3U8Falcon command-line tool.

## Installation

```bash
# Build from source
cd m3u8-falcon
swift build -c release

# Copy to PATH
cp .build/release/m3u8-falcon /usr/local/bin/
```

## Commands

### `download` - Download M3U8 Videos

Downloads M3U8 playlist files and all their associated video segments.

#### Syntax

```bash
m3u8-falcon download <URL> [OPTIONS]
```

#### Arguments

- `<URL>` - The M3U8 playlist URL (required)

#### Options

- `--name <NAME>`, `-n` - Custom output filename (saved as .mp4)
- `--verbose`, `-v` - Show verbose output
- `--key <KEY>` - Custom AES-128 decryption key (hex string, 16 bytes)
- `--iv <IV>` - Custom AES-128 initialization vector (hex string, 16 bytes)

#### Examples

```bash
# Basic download
m3u8-falcon download https://example.com/video.m3u8

# Download with custom name
m3u8-falcon download https://example.com/video.m3u8 --name my-video

# Download with verbose output
m3u8-falcon download https://example.com/video.m3u8 -v

# Download encrypted video with custom key
m3u8-falcon download https://example.com/video.m3u8 \
  --key 0123456789abcdef0123456789abcdef \
  --iv 0123456789abcdef0123456789abcdef \
  --name my-video -v
```

### `extract` - Extract M3U8 Links

Extracts M3U8 links from web pages.

#### Syntax

```bash
m3u8-falcon extract <URL> [OPTIONS]
```

#### Arguments

- `<URL>` - The web page URL to analyze (required)

#### Options

- `--methods <METHODS>` - Extraction methods to use (comma-separated)
- `--show-extractors` - Show registered extractors
- `--verbose`, `-v` - Show verbose output

#### Examples

```bash
# Extract links from a page
m3u8-falcon extract "https://example.com/video-page"

# Use specific extraction method
m3u8-falcon extract "https://example.com/video-page" --methods direct-links

# Show registered extractors
m3u8-falcon extract "https://example.com/video-page" --show-extractors
```

### `info` - Display Tool Information

Displays information about the tool and system.

#### Syntax

```bash
m3u8-falcon info
```

#### Output

- Tool version
- Swift version
- System information
- FFmpeg availability

#### Example

```bash
m3u8-falcon info
```

## Global Options

- `--help`, `-h` - Show help information
- `--version` - Show version information

## Exit Codes

- `0` - Success
- `1` - General error
- `2` - Invalid arguments

## Configuration

### Environment Variables

Currently, M3U8Falcon does not use environment variables. All configuration is done via command-line options.

### Output Location

By default, videos are saved to the user's Downloads directory (`~/Downloads/`).

## Troubleshooting

### FFmpeg Not Found

```bash
# Install FFmpeg
brew install ffmpeg

# Verify installation
which ffmpeg
```

### Permission Denied

```bash
# Make sure the tool is executable
chmod +x /usr/local/bin/m3u8-falcon
```

### Network Errors

- Check your internet connection
- Verify the M3U8 URL is accessible
- Try using verbose mode (`-v`) for more details

## See Also

- **[Getting Started](Getting-Started)** - Installation guide
- **[Examples](Examples)** - Usage examples
- **[Troubleshooting](Troubleshooting)** - Common issues
- **[API Documentation](API-Documentation)** - Library API reference
