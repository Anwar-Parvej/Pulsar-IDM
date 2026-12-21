# Pulsar IDM for Linux · Alpha 2

[**Download the amd64 installer**](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/linux-v1.1.0-alpha2/pulsar-idm_1.1.0-alpha2_amd64.deb) · 1.1.0-alpha2 · unsigned preview

This native Linux edition puts file downloads, a persistent queue and optional media tools in one desktop window. Each transfer has its own progress dialog. Use **Download Later** to queue a job or schedule a time while Pulsar is running. Choose a numbered copy or replace an existing file after the new download succeeds.

## What's new in Alpha 2

Adaptive validated HTTP range requests (1–32, default 16), smoothed decimal throughput and ETA, live connection rows, thin turquoise range map, resizable progress dialog and improved dark theme. Servers without usable ranges or validators fall back safely. The existing platform bridge and extension v1.5.4 remain; v1.5.7 has not been verified on Linux.

## Install

Targets current Debian-family x64 desktops with glibc 2.38 or later and Qt 5.15 (built against Debian 13). Older distributions such as Debian 12 are not supported by this build. Actual distribution compatibility still needs hands-on testing. Use a test system and a normal desktop account. No ARM build is included.

Download the package, open a terminal in its folder and check the file before installing.

```sh
echo '7c7ebcc994d0de8d7da6a075f1628275ea83e92434a0d21b8487ff557a5599e6  pulsar-idm_1.1.0-alpha2_amd64.deb' | sha256sum -c -
```

Continue only if the result is **OK**.

```sh
sudo apt install ./pulsar-idm_1.1.0-alpha2_amd64.deb
pulsar-idm
```

You can also launch **Pulsar IDM** from the applications menu. Try **Add URL** with a small public file first. Pause and resume depend on server support. Media downloads require a current yt-dlp and FFmpeg. Try **Video / MP3** with a link you have permission to download. Site support varies.

## Browser setup

Restart the browser after installation. The package installs native messaging manifests and includes the Chromium extension runtime.

- **Chrome, Chromium, Edge or Brave** — Open Extensions, enable Developer mode, choose **Load unpacked** and select `/usr/share/pulsar-idm/ChromeExtension`.
- **Firefox 142+** — Use the [signed 1.5.4 extension](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/v1.0.0/Pulsar-IDM-1.5.4.xpi). If downloaded to disk, open Add-ons Manager and choose **Install Add-on From File**.
- Test a direct link. If the dialog does not appear, use **Add URL**. Sandboxed browser packages such as Snap or Flatpak may restrict native messaging. The desktop app does not import your browser cookies.

## Test status and removal

Nine shared HTTP range regression cases passed, with actual peak 16 and 32 concurrent requests and byte-identical output. Automated Linux checks with a local HTTP server covered file contents, pause and range resume, queue restoration, destination conflicts, replacement, MP4, MP3 and simulated native messages. The packaged executable was tested after extraction with Qt running offscreen. Clean installation, real browser capture, live media sites, tray behavior and window focus still need desktop testing.

The queue stores URLs and destination paths locally under `$XDG_DATA_HOME/RumiPK/Pulsar-IDM` (normally `~/.local/share/RumiPK/Pulsar-IDM`). Avoid sharing queue files or private links. Exit Pulsar, remove the browser extension and run `sudo apt purge pulsar-idm` to uninstall. Personal downloads and user data remain.

[Report an issue](https://github.com/Anwar-Parvej/Pulsar-IDM/issues) with your distro, browser packaging and steps to reproduce.

© 2026 Rumi PK · [Personal, non-commercial use only](../LICENSE.txt) · [Support](mailto:psrumi@yahoo.com)
