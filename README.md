# RPC SoundCloud Updates

RPC SoundCloud is an independent integration that displays your SoundCloud listening activity in Discord Rich Presence. It is developed and maintained by **dtkzipp**.

This public repository is the official distribution channel for Windows Companion installers and updates. The source code is maintained in a separate private repository.

> [!IMPORTANT]
> The Windows Companion is not digitally signed and has not been independently security-audited by a third party to the maintainer's knowledge. It is not an official SoundCloud, Discord or Mozilla product. Download it only if you trust the maintainer and are comfortable running unsigned software. The browser extension is a separate component.

## Requirements

- Windows 10 or Windows 11, 64-bit (x64).
- Discord Desktop running on Windows.
- Firefox 140 or later, or a compatible version of Zen Browser.
- The compatible RPC SoundCloud browser extension installed separately.
- An internet connection for SoundCloud, Discord and update checks.

The Windows Companion includes its .NET runtime. You do not need to install the .NET SDK, Git, GitHub CLI or developer tools. Installation normally does not require administrator privileges. Chrome, Edge, macOS and Linux are not supported by this Windows package.

This repository does not distribute the browser extension. Contact the maintainer for access to a compatible signed extension if you do not already have it. Do not disable browser extension signature verification.

## Download

Download the latest stable Windows Companion from the [official Releases page](https://github.com/dtkzipp/RPC-Soundcloud-Updates/releases).

| File | Purpose |
| --- | --- |
| `RPC-SoundCloud-Setup.exe` | Windows Companion installer and manager |
| `RPC-SoundCloud-Setup.exe.sha256` | SHA-256 checksum of the installer |

Windows release tags follow the format `windows-vX.Y.Z`. GitHub's automatically generated source-code archives are not installers and do not contain the private application source.

## Security and verification

The installer is currently unsigned. Windows SmartScreen may display "Windows protected your PC", or Windows may identify the publisher as unknown. An unsigned file does not automatically mean it is malicious or safe. GitHub hosting and a checksum are not security certifications.

- Do not disable SmartScreen, Microsoft Defender or other security protections.
- Download only from the official repository above, not third-party mirrors or unsolicited links.
- Check the installer SHA-256 against the checksum published with the same release.
- Scan the file with your security software. If it is flagged or you are unsure about its origin, do not run it; contact the maintainer.

To verify a download, open PowerShell in the folder containing both downloaded files:

```powershell
$expected = (Get-Content -LiteralPath ".\RPC-SoundCloud-Setup.exe.sha256" -Raw).Trim()
$actual = (Get-FileHash -LiteralPath ".\RPC-SoundCloud-Setup.exe" -Algorithm SHA256).Hash
if ($expected -match '^[0-9a-fA-F]{64}$' -and $actual -eq $expected) {
    Write-Host "SHA-256 matches." -ForegroundColor Green
} else {
    throw "Invalid checksum or mismatch. Do not run this installer."
}
```

A matching checksum verifies consistency with the published file, not the identity of its author or the absence of malware. The executable and checksum are distributed through the same repository.

## Installation

1. Download and verify the installer as described above.
2. Completely close Firefox and Zen Browser, including background processes.
3. Run the verified installer if you trust its origin, then select **Install**.
4. Ensure the compatible browser extension is installed.
5. Open Discord Desktop, reopen your browser and play a track on SoundCloud.

The Companion installs per user under `%LOCALAPPDATA%\RPC-Soundcloud` and registers a Firefox-compatible native messaging host in the current user's Windows registry. It communicates with Discord through local IPC. No Discord account token is required.

The installer also serves as the Companion management application. Use the installed shortcut to manage preferences, repair or uninstall it.

## Discord activity and preferences

When a track plays, RPC SoundCloud can display the title, artist, artwork, listening progress and SoundCloud links in Discord, depending on available metadata and Discord client behavior.

- **Discord status display:** choose SoundCloud, Artist name (default), or Track title.
- **Expose track link:** optionally make the title and artwork link to the exact public track URL in compatible clients. This setting is disabled by default; separate SoundCloud activity buttons may still expose track or artist URLs.

Preferences are saved locally and applied on subsequent eligible presence refreshes. Discord may render activity differently across clients and versions.

## Updates

Starting with Windows Companion v0.8.14, the Companion checks this public repository for new stable releases approximately once per hour while the native host is running. It can notify you of available updates.

To install an update, close Firefox and Zen completely, open the Companion and select **Update / Repair**. The updater downloads the installer, checks its SHA-256 and executable version, and starts the update process. Browser reopening may be required. Updates are not silently installed in the background.

**Migration from v0.8.13 or older:** download a current installer from this repository and install it over the existing installation once. Older versions point to the former source repository and cannot discover updates here. Uninstallation is not normally required; existing preferences should be preserved.

The browser extension has its own version and update process. Updating the Windows Companion does not automatically update the extension.

## Uninstallation

1. Close Firefox and Zen Browser completely.
2. Open the installed Windows Companion and select **Uninstall**.
3. Confirm removal of the Companion and its local configuration.
4. Remove the browser extension separately from your browser's add-ons manager if you no longer want to use it.

The Companion removes its own installation directory, local preferences, native messaging registration and installed shortcuts. It does not uninstall Discord or your browser.

## Privacy and permissions

The browser extension reads SoundCloud playback information, including track title, artist, artwork, public track and profile URLs, timestamps and playback state. It retrieves public artist avatar metadata. Current source versions do not collect artist biographies or locations.

The extension uses browser permissions for native messaging, tabs, alarms and SoundCloud website access. These support playback detection and communication with the Windows Companion. It does not request microphone or camera permissions, Discord authentication tokens or passwords.

The Companion sends presence data to Discord Desktop through local IPC; there is no dedicated project telemetry server for listening activity. SoundCloud and its CDN are used for artwork and metadata, and GitHub is contacted for release information and update downloads. These third-party services have their own privacy policies.

Discord controls who can see your activity. Review your Discord activity privacy settings before using the integration if you do not want others to see what you listen to.

## Troubleshooting

If your listening activity does not appear:

- Make sure Discord Desktop is running, the compatible extension is installed and SoundCloud is actively playing.
- Check that Discord activity sharing is enabled.
- Reload SoundCloud after installing or updating the extension.
- Completely close Firefox and Zen, run **Update / Repair**, then reopen your browser.
- If an update fails, verify your connection and download the latest installer from the official Releases page.

For persistent issues, report the Windows Companion and extension versions, Windows version, browser and relevant error messages. Review logs and screenshots before sharing them publicly.

## Source code access and support

The source code is not included in this repository. For source access, contributions or collaboration, [open an issue](https://github.com/dtkzipp/RPC-Soundcloud-Updates/issues/new) titled `Source code access request`. Access is considered case by case and is not guaranteed.

Use [GitHub Issues](https://github.com/dtkzipp/RPC-Soundcloud-Updates/issues) for bug reports, questions and feedback. Issues are public; do not post passwords, tokens, private contact details or other sensitive information. For security concerns, request a private contact method without posting exploit details or personal data publicly.

The project is maintained independently. Compatibility and uninterrupted operation are not guaranteed, particularly after changes to SoundCloud, Discord or browsers.

Developer profile: [dtkzipp](https://github.com/dtkzipp).

RPC SoundCloud is not affiliated with or endorsed by SoundCloud, Discord or Mozilla.

---

Developed and maintained by **dtkzipp**.
