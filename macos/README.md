Pulsar IDM for macOS • 1.0.0 Alpha 1
====================================

[**Download the universal ZIP**](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/macos-v1.0.0-alpha1/Pulsar-IDM-macOS-1.0.0-alpha1-universal.zip) · [Pre-release notes](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/tag/macos-v1.0.0-alpha1)

Verify the archive in Terminal from your download directory.

```sh
shasum -a 256 Pulsar-IDM-macOS-1.0.0-alpha1-universal.zip
```

Expected SHA-256 `3ab7c7c49d39b7ede2c7e499dcfa6c0adb0ac06864f7d80e0a38607970a65a37`

Experimental Universal 2 application for Apple Silicon and Intel. Targets macOS 12 or later. Cross-compiled and checked structurally. Launch, file permissions and browser integration have not been tested on a Mac.

This ZIP has no Apple Developer ID signature or notarization. Gatekeeper may block the app. Leave macOS security protections enabled. If blocked, report the message and wait for a verified build.

Getting started
---------------

1. Verify the ZIP against the SHA-256 in the GitHub release, then extract it in Finder.
2. Move Pulsar IDM.app to Applications and launch it. Use a test account and a disposable folder for your first transfer.
3. Paste a public HTTP or HTTPS link. Choose Direct file and Save & Start. For duplicates, choose another name or confirm replacement. The previous file stays in place until the transfer finishes.
4. Download Later stores a job in the queue. Enter a positive delay in minutes to schedule it. Keep the app open. Start selected runs a queued job. Only one transfer runs at a time.
5. Pause and Resume apply to a running transfer. Stop deletes the partial download. Restarting a stopped or interrupted job starts from the beginning.

Optional media and browser integration
--------------------------------------
Media presets require current yt-dlp and FFmpeg installed in standard Homebrew locations. The resolutions are preferences. Results depend on site support and available formats. Only download content you have permission to save.

Keep Pulsar open. Click Browsers and confirm Register to write per-user native host manifests. For Chrome, Edge or Brave, enable Developer mode on the browser's Extensions page and load the ChromeExtension directory shown in Finder with Load unpacked. For Firefox use the [signed Pulsar 1.5.4 XPI](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/v1.0.0/Pulsar-IDM-1.5.4.xpi) from the Windows v1.0.0 release. Restart your browser. Test with a small public file. Extensions can read pages and manage downloads. Safari is not included.

Local data and removal
----------------------
The queue and pending browser requests can contain private URLs and paths in ~/Library/Application Support/Pulsar IDM. Browser cookies are not imported. Remove sensitive entries after use and do not share queue files.

To uninstall, remove the extension, quit Pulsar and move the app to Trash. If you registered browsers, remove only com.pulsar.desktop.rc09.json from the NativeMessagingHosts folder in each of these locations under ~/Library/Application Support:
`Google/Chrome`, `Microsoft Edge`, `BraveSoftware/Brave-Browser` and `Mozilla`.
Personal queue data remains until you remove the Pulsar IDM folder. Keep your downloaded files.

Report issues at https://github.com/Anwar-Parvej/Pulsar-IDM/issues with macOS version, chip type and reproduction steps. Remove private URLs and paths.
© 2026 Rumi PK • Personal, non-commercial use only. See LICENSE.txt.
