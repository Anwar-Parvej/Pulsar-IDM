<p align="center">
  <img src="assets/banner.png" width="100%" alt="Pulsar IDM — Download manager for Windows x64. The progress window shows transfer speed, time remaining and pause controls.">
</p>

<p align="center">
  <a href="https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/v1.1.0-r24/Pulsar-Setup-v1.1.0-r24-x64.exe"><img src="https://img.shields.io/badge/%E2%86%93_Download_for_Windows_x64-087F8C?style=for-the-badge" height="36" alt="Download Pulsar IDM v1.1.0-r24 for Windows x64"></a>
  &nbsp;
  <a href="https://github.com/Anwar-Parvej/Pulsar-IDM/releases/tag/v1.1.0-r24"><img src="https://img.shields.io/github/downloads/Anwar-Parvej/Pulsar-IDM/v1.1.0-r24/Pulsar-Setup-v1.1.0-r24-x64.exe?style=for-the-badge&amp;label=Downloads&amp;labelColor=102A43&amp;color=15B8CA&amp;displayAssetName=false" height="36" alt="Windows installer download count for v1.1.0-r24"></a>
</p>

<p align="center">
  <a href="https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/linux-v1.1.0-alpha2-r05/pulsar-idm_1.1.0-alpha2-r05_amd64.deb"><img src="https://img.shields.io/badge/%E2%86%93_Download_for_Linux_amd64-AC490E?style=for-the-badge&amp;logo=linux&amp;logoColor=white" height="36" alt="Download Pulsar IDM for Linux amd64 (.deb), Alpha 2 r05"></a>
  &nbsp;
  <a href="https://github.com/Anwar-Parvej/Pulsar-IDM/releases/tag/linux-v1.1.0-alpha2-r05"><img src="https://img.shields.io/github/downloads/Anwar-Parvej/Pulsar-IDM/linux-v1.1.0-alpha2-r05/pulsar-idm_1.1.0-alpha2-r05_amd64.deb?style=for-the-badge&amp;label=Downloads&amp;labelColor=102A43&amp;color=F59E0B&amp;displayAssetName=false" height="36" alt="Linux installer download count for Alpha 2 r05"></a>
  <br>
  <a href="linux/README.md">Linux Alpha 2 r05 · .deb · Installation and test status</a>
</p>

<p align="center">
  <a href="https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/macos-v1.1.0-alpha2-r05/Pulsar-IDM-macOS-1.1.0-alpha2-r05-universal.zip"><img src="https://img.shields.io/badge/%E2%86%93_Download_for_macOS-494190?style=for-the-badge&amp;logo=apple&amp;logoColor=white" height="36" alt="Download Pulsar IDM for macOS Alpha 2 r05, Apple Silicon and Intel"></a>
  &nbsp;
  <a href="https://github.com/Anwar-Parvej/Pulsar-IDM/releases/tag/macos-v1.1.0-alpha2-r05"><img src="https://img.shields.io/github/downloads/Anwar-Parvej/Pulsar-IDM/macos-v1.1.0-alpha2-r05/Pulsar-IDM-macOS-1.1.0-alpha2-r05-universal.zip?style=for-the-badge&amp;label=Downloads&amp;labelColor=102A43&amp;color=8875DB&amp;displayAssetName=false" height="36" alt="macOS Alpha 2 r05 ZIP download count"></a>
  <br>
  <a href="macos/README.md">macOS Alpha 2 r05 · Universal ZIP · Setup and test status</a>
  <br>
  <sub>Native CI build · Experimental · Not notarized · Mac desktop testing pending</sub>
</p>

<p align="center">
  <a href="https://github.com/Anwar-Parvej/Pulsar-IDM/releases">All releases</a> · <a href="#installation">Installation</a> · <a href="#browser-setup">Browser setup</a> · <a href="#video-and-mp3">Video and MP3</a> · <a href="#support">Support</a>
</p>

**Pulsar IDM** sends downloads from your browser to a Windows desktop app. Choose a folder, start the transfer now or queue it for later. Each download has its own progress window, which can be minimized to the taskbar or system tray and automatically closes after successful completion.

| When you want to… | Use |
| --- | --- |
| Save files to the right place | Choose a category and remember its folder. |
| Return to a download later | Select **Download Later** and start it from the queue. |
| Avoid overwriting a file | Keep a numbered copy or replace the existing file after the download. |
| Find a finished download | Select **Open file** or **Open folder** in the completion window. |

## Windows r24 · Smart Queue Integration

- Right-click a direct HTTP or HTTPS file link and choose **Download Later with PIDM** to add it to **Main → Pending**. The app checks for duplicates and skips the download dialog. Start the queue when ready.
- For temporary or session-bound links, use the browser download. Automated queue checks passed. Manual desktop and live browser tests are pending.

- The progress bar, title and floating indicators follow incoming HTTP(S) data across parallel connections. Pulsar samples progress every 125 ms. Resuming uses the part saved to disk, so the percentage can drop after a pause or retry.
- Choose separate designs for the download window and desktop widget in **Options → Appearance → Circular Progress Style**. Choose Classic, Comet Dots, Pulse Dial, Orbit or Soft Segments.
- Drag the floating ring to move it. Hover for speed and ETA, double-click for details or right-click for controls. The × hides only that ring. Adjust size, opacity and startup behavior in **Options → General**.
- Select which files to capture under **Options → File Types**. Review recent capture decisions in the session log.

Before upgrading, back up `%LOCALAPPDATA%\PulsarVideoTest`, pause active downloads, exit Pulsar from the tray and close your browsers.

## Linux and macOS previews

Alpha 2 r05 adds bandwidth controls, verified mirrors and transfer monitoring on Linux amd64 and macOS Universal. Use Studio to schedule queues, adjust speed limits and verify files. Both packages include browser extension v1.5.7. Direct queueing from the v1.5.9 menu is currently a Windows feature. Both **pre-releases** passed automated transfer tests. Desktop installation and live browser capture still need testing. See the platform guides above for requirements and SHA-256 checksums.

## Installation

**Windows x64 · Installer v1.1.0-r24 · Browser extension v1.5.9**

1. [Download the Windows x64 installer](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/v1.1.0-r24/Pulsar-Setup-v1.1.0-r24-x64.exe) (`Pulsar-Setup-v1.1.0-r24-x64.exe`, 63.50 MiB).
2. Check the installer against the SHA-256 hash on the [v1.1.0-r24 release page](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/tag/v1.1.0-r24). The installer is unsigned.
3. Open Setup normally (no Run as administrator), review the license and launch **Pulsar Download Manager**. If the old copy is in Program Files, Settings → Apps must remove it first; that removal may ask for administrator permission once.
4. Connect your browser below. To download video or MP3 files, also install the [video tools](#video-and-mp3).

<details>
<summary>Verify the installer in PowerShell</summary>

Open PowerShell in the folder containing the downloaded installer and run

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Pulsar-Setup-v1.1.0-r24-x64.exe'
```

Compare the full hash with the SHA-256 hash on the [v1.1.0-r24 release page](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/tag/v1.1.0-r24). If the values differ, stop and download the installer again from Releases.

</details>

## Browser setup

Use extension **v1.5.9** for direct queueing on Windows r24. If Chrome, Edge or Brave already loads the installed folder, reload the extension and check its version. If it points to an older folder, load the updated folder below.

| Browser | Open this address | Extension |
| --- | --- | --- |
| Google Chrome | `chrome://extensions/` | ChromeExtension |
| Microsoft Edge | `edge://extensions/` | ChromeExtension |
| Brave | `brave://extensions/` | ChromeExtension |
| Mozilla Firefox 142+ | `about:addons` | Signed Firefox XPI |

**Chrome, Edge and Brave** — Turn on **Developer mode**, click **Load unpacked** and select the installed `ChromeExtension` folder. The default location is

```text
%LOCALAPPDATA%\Programs\Pulsar Download Manager\ChromeExtension
```

**Firefox** — Download the [signed Firefox extension v1.5.7](https://github.com/Anwar-Parvej/Pulsar-IDM/releases/download/v1.1.0-r11/Pulsar-IDM-1.5.7.xpi) from its original r11 release (Firefox 142+). This signed version is bundled with r24 and lacks the new queue menu. Firefox v1.5.9 is unsigned and intended for temporary testing only. In **Add-ons Manager**, open the gear menu, choose **Install Add-on From File…** and select the XPI. Review the requested permissions and confirm.

**Try it** — With Pulsar running, click a direct download link. The **Download File Info** window lets you choose a file name and location before the transfer starts.

## Video and MP3

1. Run **Install Pulsar video tools** from the Windows Start menu. If you already have yt-dlp, FFmpeg and Deno, use **Locate** in the Video window to select them.
2. Play a video on a supported page and click **Download this video**.
3. Choose a resolution and format, or select **MP3** from the audio options. Available formats vary by video.

<details>
<summary>What if the browser handles the download itself?</summary>

Check that Pulsar is running in the system tray and that its extension is enabled in the browser profile you are using. If another download manager also captures links, temporarily disable its extension and retry a direct file link.

</details>

## Support

For help, include your operating system and version, browser version and the step where the issue occurred. Remove private download links and personal file paths from screenshots.

**Rumi PK** · Development, design and engineering  
[Email support](mailto:psrumi@yahoo.com) · [GitHub](https://github.com/Anwar-Parvej) · [Twitter](https://twitter.com/psrumi)

**Proprietary software for personal, non-commercial use.** Read the [license and disclaimer](LICENSE.txt) before use.

© 2026 Rumi PK. All rights reserved.
