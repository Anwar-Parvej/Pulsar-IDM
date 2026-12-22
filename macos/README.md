Pulsar IDM for macOS • 1.1.0 Alpha 2 r01
====================================

[**Download the universal ZIP**](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/macos-v1.1.0-alpha2-r01/Pulsar-IDM-macOS-1.1.0-alpha2-r01-universal.zip) · [Pre-release notes](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/tag/macos-v1.1.0-alpha2-r01)

Verify the archive in Terminal from your download directory.

```sh
shasum -a 256 Pulsar-IDM-macOS-1.1.0-alpha2-r01-universal.zip
```

Expected SHA-256 `536572a13316b73be19cba461444180935791bc52fd2ef8a4e51766b2aef5fa7`

Experimental Universal 2 application for Apple Silicon and Intel. Targets macOS 12 or later. Cross-compiled and checked structurally. Launch, file permissions and browser integration have not been tested on a Mac.

This ZIP has no Apple Developer ID signature or notarization. Gatekeeper may block the app. Leave macOS security protections enabled. If blocked, report the message and wait for a verified build.

What's new in Alpha 2 r01
---------------------
Adaptive validated HTTP range requests (1–32, default 16), smoothed decimal throughput and ETA, live connection rows, a thin turquoise range map, resizable progress window and improved dark appearance. Servers without usable ranges or validators fall back safely. Nine shared HTTP range regression tests and six engine fixture checks passed on Linux; macOS runtime remains unverified. The Chromium 1.5.7 runtime and original signed Firefox 1.5.7 XPI from Windows r11 are bundled unchanged. The native bridge now uses expiring one-time tokens across separate browser ports, page-file review and confirmed link renewal for inactive direct jobs (restarts from the beginning). The extension worker was tested with mock browser APIs on Linux; actual Mac native messaging and browser capture remain unverified.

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

Keep Pulsar open. Click Browsers and confirm Register to write per-user native host manifests. For Chrome, Edge or Brave, enable Developer mode on the browser's Extensions page and load the ChromeExtension directory shown in Finder with Load unpacked. For Firefox 142+ use the bundled `Pulsar-IDM-1.5.7.xpi` in the app's Contents/Resources folder or the [same original signed Pulsar 1.5.7 XPI](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/v1.1.0-r11/Pulsar-IDM-1.5.7.xpi) from Windows r11. Restart your browser. Test with a small public file. Extensions can read pages and manage downloads. Safari is not included.

Local data and removal
----------------------
The queue and pending browser requests can contain private URLs and paths in ~/Library/Application Support/Pulsar IDM. Browser cookies are not imported. Remove sensitive entries after use and do not share queue files.

To uninstall, remove the extension, quit Pulsar and move the app to Trash. If you registered browsers, remove only com.pulsar.desktop.rc09.json from the NativeMessagingHosts folder in each of these locations under ~/Library/Application Support:
`Google/Chrome`, `Microsoft Edge`, `BraveSoftware/Brave-Browser` and `Mozilla`.
Personal queue data remains until you remove the Pulsar IDM folder. Keep your downloaded files.

Report issues at https://github.com/Anwar-Parvej/Pulsar-IDM/issues with macOS version, chip type and reproduction steps. Remove private URLs and paths.
© 2026 Rumi PK • Personal, non-commercial use only. See LICENSE.txt.
