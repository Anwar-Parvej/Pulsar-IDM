# Pulsar IDM for Linux · Alpha 2 r04

[**Download the amd64 installer**](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/linux-v1.1.0-alpha2-r04/pulsar-idm_1.1.0-alpha2-r04_amd64.deb) · 1.1.0-alpha2-r04 · unsigned preview

## What's new in Alpha 2 r04

Open **Studio** to set speed limits, schedule named queues, manage playlists, verify files and back up settings. Multiple transfers can run together. Each has a movable progress ring. Click × on a ring to hide it while the download continues. The title shows the filename and percentage when the total size is known.

Quit the previous version and back up your profile before upgrading. Enable login startup in Studio if desired. Keep Pulsar running for scheduled jobs. Stop & Keep preserves partial data. Resume depends on the server and transfer type. Quotas are estimates, speed changes apply at the next start, FTP is anonymous and some Bengali labels remain in English.

Automated offscreen checks covered parallel downloads, floating rings, pause, queue restoration and file integrity. Local HTTP tests reached 16 and 32 concurrent connections. Real desktop installation, browser capture, tray behavior and live media sites still need hands-on testing.

## Install

Targets current Debian-family x64 desktops with glibc 2.39 or later and Qt 5.15 (built on GitHub Actions Ubuntu 24.04). Older distributions such as Debian 12 are not supported by this build. Actual distribution compatibility still needs hands-on testing. Use a test system and a normal desktop account. No ARM build is included.

Download the package, open a terminal in its folder and check the file before installing.

```sh
echo '96103188b303ec7f547829652a5f853b84d6920fc1f834339b0a49a51bc8eb4b  pulsar-idm_1.1.0-alpha2-r04_amd64.deb' | sha256sum -c -
```

Continue only if the result is **OK**.

```sh
sudo apt install ./pulsar-idm_1.1.0-alpha2-r04_amd64.deb
pulsar-idm
```

You can also launch **Pulsar IDM** from the applications menu. Try **Add URL** with a small public file first. Pause and resume depend on server support. Media downloads require a current yt-dlp and FFmpeg. Try **Video / MP3** with a link you have permission to download. Site support varies.

## Browser setup

Restart the browser after installation. The package installs native messaging manifests and includes the Chromium extension runtime.

- **Chrome, Chromium, Edge or Brave** — Open Extensions, enable Developer mode, choose **Load unpacked** and select `/usr/share/pulsar-idm/ChromeExtension`.
- **Firefox 142+** — Use `/usr/share/pulsar-idm/Pulsar-IDM-1.5.7.xpi` or the [same original signed 1.5.7 extension](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/v1.1.0-r11/Pulsar-IDM-1.5.7.xpi). If downloaded to disk, open Add-ons Manager and choose **Install Add-on From File**.
- Test a direct link. If the dialog does not appear, use **Add URL**. Sandboxed browser packages such as Snap or Flatpak may restrict native messaging. The desktop app does not import your browser cookies.

## Local data and removal

The queue stores URLs and destination paths locally under `$XDG_DATA_HOME/RumiPK/Pulsar-IDM` (normally `~/.local/share/RumiPK/Pulsar-IDM`). Avoid sharing queue files or private links. Exit Pulsar, remove the browser extension and run `sudo apt purge pulsar-idm` to uninstall. Personal downloads and user data remain.

[Report an issue](https://github.com/Anwar-Parvej/Pulsar-IDM/issues) with your distro, browser packaging and steps to reproduce.

© 2026 Rumi PK · [Personal, non-commercial use only](../LICENSE.txt) · [Support](mailto:psrumi@yahoo.com)
