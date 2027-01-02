Pulsar IDM for macOS • 1.1.0 Alpha 2 r05
====================================

[**Download the universal ZIP**](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/macos-v1.1.0-alpha2-r05/Pulsar-IDM-macOS-1.1.0-alpha2-r05-universal.zip) · [Pre-release notes](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/tag/macos-v1.1.0-alpha2-r05)

Verify the archive in Terminal from your download directory.

```sh
shasum -a 256 Pulsar-IDM-macOS-1.1.0-alpha2-r05-universal.zip
```

Expected SHA-256 `20c588f2049cc7154a9eb31b78bbf76b475d7fe5ff5fc742bb17e8000609083b`

Experimental Universal 2 application for Apple Silicon and Intel. Targets macOS 12 or later. Built natively with Apple SDK on a macOS 15 arm64 GitHub Actions runner. Verified both Intel and Apple Silicon slices in the app, host and worker, ZIP integrity, executable permissions and bundle metadata. GUI launch, actual installation, Intel runtime, menu bar and browser integration remain unverified.

This ZIP has no Apple Developer ID signature or notarization. Gatekeeper may block the app. Leave macOS security protections enabled. If blocked, report the message and wait for a verified build.

What's new in Alpha 2 r05
--------------------------

Use **Studio → Queues** to add trusted HTTPS mirrors and the publisher's expected hash. Select a transfer to monitor progress or verify a file. Repair checks a replacement before overwriting the original.

Open **Studio** to set speed limits, schedule named queues, manage playlists, verify files and back up settings. Multiple transfers can run together. Each has a movable progress ring. Click × on a ring to hide it while the download continues. The title shows the filename and percentage when the total size is known.

Quit the previous version and back up your profile before upgrading. Enable login startup in Studio if desired. Keep Pulsar running for scheduled jobs. Stop & Keep preserves partial data. Resume depends on the server and transfer type. Quotas are estimates, speed changes apply at the next start, FTP is anonymous and some Bengali labels remain in English.

Automated checks covered the browser extension contract, range transfers, resume and live bandwidth changes. Desktop installation and live browser tests are pending.

Getting started
---------------

1. Check the SHA-256 above, extract the ZIP in Finder, then move Pulsar IDM.app to Applications before launching.
2. Check the imported queue and category folders from the previous Mac version before resuming transfers. The app keeps the original files. Try a small public download first.
3. Use the bundled v1.5.7 extension. The Windows r24 direct queue menu is unavailable in this preview. For browser capture, register the native host at first launch or in Studio. Open the app bundle with Show Package Contents. In Chrome, Chromium, Edge or Brave, enable Developer mode in Extensions and use Load unpacked with `Contents/Resources/ChromeExtension`. In Firefox 142+ install `Contents/Resources/Pulsar-IDM-1.5.7.xpi` from Add-ons Manager. Restart your browser. Safari is unsupported.
4. For media you have permission to download, install current yt-dlp and FFmpeg. The optional installer in Studio uses Homebrew.

Local data and removal
----------------------

Queue files can contain private URLs and paths. Keep both the original profile and the new `~/Library/Application Support/RumiPK/Pulsar-IDM` folder private. To uninstall, turn off login startup, remove the browser extension, quit Pulsar and move the app to Trash. If you registered browsers, remove only the Pulsar manifest `com.pulsar.desktop.rc09.json` from the corresponding NativeMessagingHosts folders. Personal downloads and profile data remain.

Report issues at https://github.com/Anwar-Parvej/Pulsar-IDM/issues with macOS version, chip type and reproduction steps. Remove private URLs and paths.
© 2026 Rumi PK • Personal, non-commercial use only. See LICENSE.txt.
