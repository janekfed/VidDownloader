# VidDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

**From a copied link to a video saved on your PC.**

VidDownloader is a Windows app for downloading videos from YouTube, Instagram, and Facebook. Copy a video link and launch the app. It saves short clips as MP4 for sharing and longer videos as MKV.

[Download VidDownloader](https://github.com/janekfed/VidDownloader/releases/latest)

## Quick Start

1. Download `VidDownloader_v1.0_EN.zip` or `VidDownloader_v1.0_PL.zip` from **Assets** and extract the entire archive.
2. Copy the video link to your clipboard.
3. Run `VidDownloader_v1.0_EN.cmd` for English or `VidDownloader_v1.0_PL.cmd` for Polish.
4. The download starts automatically. If the clipboard has no valid link, copy one and press **Enter** in the app window.

Videos are saved in `Downloads\VidDownloader`. If you moved or redirected your Windows Downloads folder, the app creates the `VidDownloader` subfolder in its current location.

## Key Features

- Start automatically from a video link on the clipboard.
- Handle YouTube videos, Instagram Reels, and Facebook video links, including Facebook Watch.
- Save videos under 20 minutes as MP4 with H.264 video and AAC audio when an audio track is available.
- Save videos of 20 minutes or longer, or with an unknown duration, as MKV without re-encoding.
- Find the Windows Downloads folder automatically and save videos in its `VidDownloader` subfolder.
- Preserve existing files by adding a number when a filename is already in use.
- Follow the three stages of processing in the console.
- Use the application in English or Polish.

## How It Works

VidDownloader uses yt-dlp to read the video details and download the available streams. FFprobe inspects the downloaded file. FFmpeg creates the final MP4 or repackages the streams into MKV when needed.

After saving the video, the app opens `Downloads\VidDownloader` and closes. If something fails, the window stays open so you can read the error.

## Privacy and Video Quality

The app connects to the source site to retrieve the video. Video conversion takes place on your computer, and the result is saved locally.

MP4 output is encoded for compatibility with sharing apps. MKV output keeps the downloaded streams. Source quality and availability depend on the video and the site.

## Requirements

- Windows 10 or Windows 11 with Windows PowerShell 5.1.
- Internet access.
- yt-dlp, FFmpeg, and FFprobe available on PATH or beside the script.
- An FFmpeg build with the `zscale` filter for HDR-to-SDR conversion when creating MP4.

## Third-Party Software

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) retrieves video details and downloads streams.
- [FFmpeg and FFprobe](https://ffmpeg.org/) convert, repackage, and inspect media files.

## Feedback

If a download fails, include your Windows version, VidDownloader version, source site, and error text when [opening an issue](https://github.com/janekfed/VidDownloader/issues/new).
