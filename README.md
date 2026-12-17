# VidDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

**From a copied link to an MP4 or MKV video.**

VidDownloader downloads videos from supported YouTube, Instagram Reels, and Facebook links on Windows. It supports individual videos and batch downloads from YouTube channels, with MP4 or MKV output based on duration and HDR availability.

[Download VidDownloader](https://github.com/janekfed/VidDownloader/releases/latest)

## Quick Start

1. Download `VidDownloader_v2.1_Windows_x64_EN.zip` from **Assets** and extract the entire archive into the folder where you want to keep the app.
2. Run `Create shortcut with icon.cmd`. It creates a **VidDownloader** shortcut in the app folder and on the Desktop, then removes itself.
3. Copy a video link and open the shortcut. Processing starts automatically.
4. If the app is already waiting for a link, copy the link and press **Enter** in the window.

Results appear in `Downloads\VidDownloader`. The app uses the current location of your Windows Downloads folder, including if you’ve moved it.

## Downloading from a YouTube Channel

Copy the channel URL and open VidDownloader. Choose individual videos or click **Select all**, then click **Download selected**. A URL ending in `/videos`, `/shorts`, or `/streams` limits the list to that tab.

The app downloads videos one at a time. The bar shows progress across the queue, while the line above it updates with the transfer percentage, speed, and estimated time remaining. Press **Esc** or close the window with **X** to stop the current download and cancel the queue. The summary reports completed, skipped, and failed downloads.

Successful downloads are recorded in `Downloads\VidDownloader\_Logs\DownloadHistory.jsonl`. The app skips videos in the history even if you move or delete their files. It can recognize earlier YouTube downloads in the output folder by matching the title and duration.

## Desktop Window

![VidDownloader desktop window preview in English](docs/screenshots/main-en.png)

*Illustrative preview based on the application layout.*

| What you see | What it shows |
| --- | --- |
| Status | The current stage or a prompt to copy a link. |
| Progress bar | Progress for a single video or the entire queue. |
| Scrollable details | Processing messages and error details you can copy. |

The window always uses a dark theme. After a successful single download, the app opens the output folder and closes. Batch runs keep the summary visible. If processing fails, the window stays open so you can read the error.

## Video Output

| Source video | Output | Processing |
| --- | --- | --- |
| SDR under 20 minutes | MP4 | Encodes H.264 video and stereo AAC audio when an audio track is available. |
| HDR of any duration, or SDR at least 20 minutes or of unknown duration | MKV | Keeps the downloaded MKV or moves its streams into an MKV container without re-encoding them in the final step. |

VidDownloader uses the duration of the downloaded file when available and falls back to the source metadata. When HDR is available, the app selects the HDR stream and preserves it in MKV without re-encoding the video.

The filename includes the video title and a resolution label. If the resulting name is already in use, the app adds a number. Video processing runs locally.

## Setup and Requirements

Windows 10 or 11 with Windows PowerShell 5.1 and internet access. A working WinGet installation (App Installer) is needed if a download tool is missing.

The Windows x64 packages include yt-dlp 2026.12.06. The app uses that copy or an installed copy of [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [FFmpeg with FFprobe](https://ffmpeg.org/) when available. It installs missing packages through WinGet, including [Deno](https://deno.com/) if needed for a YouTube link.

Keep the `VidDownloader_Data` folder next to the shortcut setup file when you extract the ZIP. If you move the app later, run `VidDownloader.cmd` inside `VidDownloader_Data` from the new location to refresh the shortcuts.

If a service requires sign-in, you can optionally place a cookies file from your own session in the main app folder. Use `www.youtube.com_cookies.txt`, `www.instagram.com_cookies.txt`, or `www.facebook.com_cookies.txt` as appropriate.

## Feedback

Include your Windows version, the VidDownloader version, the service name, and the error details when [opening an issue](https://github.com/janekfed/VidDownloader/issues).

## ☕ Support

If you find this tool useful, consider buying me a coffee!

[![Send caffeine](https://img.buymeacoffee.com/button-api/?text=Send%20caffeine&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
