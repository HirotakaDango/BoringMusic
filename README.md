# BoringMusic

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/55e05ad7-1982-4652-bf03-eae11aed0410" />

A lightweight, single-file, self-hosted web music library and audio player powered by PHP, SQLite, and vanilla JavaScript.

## Features

- **Single-File Architecture**: Complete application (backend API, database initialization, and frontend UI) contained in one file.
- **Audio Formats Supported**: MP3, WAV, OGG, FLAC, M4A.
- **Audio Streaming**: Supports HTTP 206 Partial Content range requests for seekable playback.
- **Library Organization**: Browse by All Tracks, Albums, Artists, and Playlists with instant search and multi-criteria sorting.
- **Playlist Management**: Create, delete, append tracks, and reorder via drag-and-drop or touch controls.
- **Export / Import**: Backup and restore playlists as portable JSON tape files.
- **Built-in Player**: Play, pause, halt, previous/next, shuffle, repeat/loop, volume gain, and seek bar.
- **Tag Extraction**: Automatically reads ID3 tags and track duration if `getID3` library is present.
- **Zero Dependencies**: Runs out of the box with standard PHP and PDO SQLite.

## Requirements

- PHP 7.4+ or PHP 8.x
- `pdo_sqlite` PHP extension enabled
- Write permissions in the directory (for `mymusic.db` and `uploads/`)
- *(Optional)* [getID3](https://github.com/JamesHeinrich/getID3) located at `./getid3/getid3.php` for metadata extraction.

## Quick Start

1. Save the code as `index.php` in your web server directory.
2. Ensure directory write permissions:
   ```bash
   chmod 755 .
   ```
3. Start the PHP built-in server:
   ```bash
   php -S localhost:8000
   ```
4. Open `http://localhost:8000` in your web browser.
5. Click **+Load** to upload audio tracks.

## Directory Structure

```text
.
├── index.php         # Application core
├── mymusic.db        # SQLite database (auto-generated)
├── uploads/          # Uploaded audio files (auto-generated)
└── getid3/           # (Optional) ID3 tagging library
```
