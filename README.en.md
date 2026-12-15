<p align="center">
  <img src="assets/app-icon.png" width="112" height="112" alt="VideoDownload">
</p>

<p align="center">
  <a href="README.md">繁體中文</a> · <strong>English</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a>
</p>

# VideoDownload for desktop

Paste a video link, choose the quality, and save the video to your computer. VideoDownload automatically combines separate audio and video tracks. The interface is available in Traditional Chinese, English, Japanese, and Korean.

> **Version 0.10.4 is in internal testing. Downloads are not yet available.** Once we finish checking the licenses and corresponding source code for the bundled tools, we’ll post installers and checksums on [GitHub Releases](https://github.com/moooo-works/VideoDownload/releases).

## Installation

| Platform | Status in 0.10.4 | When the installer is available |
| --- | --- | --- |
| Mac · Apple silicon (M series) | Signed with Developer ID and notarized by Apple | Open the DMG, drag VideoDownload to Applications, then open it from there. |
| Windows · x64 | Code signing and testing on a Windows PC are pending | Run the installer, then open VideoDownload from the Start menu. |

There’s no build for Intel Macs. The desktop app includes FFmpeg, yt-dlp, and the required plugins. Keep your system’s security protections enabled during installation.

**Before upgrading**, quit the app and back up your download history. Version 0.10.4 converts existing records to an encrypted format that older versions can’t read. Avoid switching between versions that share the same history.

## Your first download

1. Select **New download**, paste a video page or direct media URL, and choose **Analyze video URL**.
2. Check the video and quality, then add it to the **Download queue**. You can track progress, pause, or resume there.
3. Open **Library** to play the finished video or show its location on disk.

By default, videos go into the `VideoDownload` folder inside Downloads. Changing the location in **Settings** affects only new downloads. Removing a history entry keeps the video file by default.

### Download several videos at once

Open **Batch downloads** and paste up to 20 URLs, one per line. Choose **Analyze all**, select the videos you want, then choose **Add selected**. In **Settings**, you can allow one to three downloads at a time.

### If the video isn’t detected or you need to sign in

Open **Source browser**, visit the video page, sign in if needed, and play the video. Choose **Identify current video**, then check the title and quality. Some sites, live streams, and videos that require sign-in may not work. DRM-protected content is unsupported.

### If a download stops

Reopen the app and resume the task in **Download queue**. If access has expired, choose **Renew access** and sign in again. Some sources require a fresh download. **Restart download** discards the progress for that task.

## Privacy and support

Videos stay on your computer. The app connects to the source website during analysis and downloading. The source browser uses a temporary session. To clear it, go to **Settings** and choose **Clear source browsing data**. Download history excludes cookies. History encryption doesn’t cover videos, filenames, or temporary files.

When reporting a problem in [Issues](https://github.com/moooo-works/VideoDownload/issues), include your operating system, app version, steps to reproduce, and the error message. Remove private URLs, cookies, account details, access tokens, and local file paths before posting.

## Licenses

Only download content you have permission to save, and follow the source website’s terms of use.

In **Settings**, choose **Open license folder** to read third-party notices offline. The `browser_scope` and `resume_guard` plugins use GPL-3.0-or-later. The main app has separate licensing terms. When a version is released, look for the corresponding source code and license files in that version’s release assets.
