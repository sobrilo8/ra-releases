<p><img src="assets/ra-readme-icon.png" alt="Ra sun logo" width="72"></p>

# Ra — Brighten Dark Games on Windows

**Game too dark?** Ra is a free, lightweight Windows tool for adjusting SDR gamma. Make shadow details easier to distinguish on compatible displays, then switch back to your normal profile from the system tray.

### [⬇ Download Ra for Windows — Free](https://github.com/sobrilo8/ra-releases/releases/download/v0.4.2-net10-preview.1/Ra-Setup-v0.4.2-net10-preview.1-win-x64.exe)

*Windows 10/11 x64 · Version 0.4.2 · No account · No ads or telemetry*

![Ra 0.4.2 toolbar, Custom curve and About & Updates windows](assets/ra-042-interface-authentic.png)

**Quick presets.** Choose Gamma 1.3 or 1.5. **One-click switching.** Toggle between your selected profile and Neutral from the tray. **Custom control.** Edit a gamma curve when you want more precision.

## Get started

1. Download and run the installer. (If you're upgrading, quit Ra first from **Settings → Quit Ra**.)
2. Look for Ra in the Windows system tray; expand hidden icons if needed. **Right-click** to choose a preset. **Left-click** to toggle between that profile and Neutral.

**Installation security:** Ra is an unsigned preview, so Windows may display a warning. Do not disable Windows security protections to run it.

**Compatibility:** Ra adjusts Windows SDR gamma, not your monitor's physical brightness. Some graphics drivers, games and display modes can override gamma changes. No specific game compatibility is guaranteed.

<details>
<summary>Technical details and limitations</summary>

- HDR, ICC/color-management, fullscreen-game, anti-cheat and multi-monitor setups have not been comprehensively tested.
- Ra isn't a display-calibration tool. On Neutral or normal exit it attempts to restore the previous gamma ramp only when it still owns the last verified change; crashes or other applications can prevent restoration.
- The installer is self-contained; you don't need to install .NET separately. **Start with Windows** is optional.
- The portable ZIP also stores local preferences. See [Privacy](PRIVACY.md) for saved files, optional update checks and Google Forms feedback.
- The public GitHub repository contains binaries and documentation, not the private development source history.

</details>

**Other links:** [Portable ZIP](https://github.com/sobrilo8/ra-releases/releases/download/v0.4.2-net10-preview.1/Ra-v0.4.2-net10-preview.1-portable-win-x64.zip) · [Release notes & SHA-256](https://github.com/sobrilo8/ra-releases/releases/tag/v0.4.2-net10-preview.1) · [Privacy](PRIVACY.md) · [Security](SECURITY.md) · [MIT license](LICENSE) · [Feedback](https://forms.gle/rtTrEG4AJ5EmLFn5A)
