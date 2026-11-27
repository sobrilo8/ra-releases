# Ra — Brighten Dark Games on Windows

**Dark scenes hard to see?** Ra makes it easy to adjust Windows SDR gamma so shadow details can become easier to distinguish on compatible displays. Choose a preset, fine-tune a Custom curve if you want, and switch back from the system tray.

**[Download Ra for Windows — Free Installer (.exe)](https://github.com/sobrilo8/ra-releases/releases/download/v0.4.2-net10-preview.1/Ra-Setup-v0.4.2-net10-preview.1-win-x64.exe)**

*Windows 10/11 x64 · No account required · Version 0.4.2*

![Actual Ra 0.4.2 toolbar, Custom gamma curve editor and About & Updates window](assets/ra-042-interface-authentic.png)

*Real Ra 0.4.2 screenshots arranged side by side; controls and text have not been redrawn.*

## Why use Ra?

- **See more in darker scenes:** Gamma presets can make shadow details easier to distinguish on supported SDR configurations.
- **Switch quickly:** Select Gamma 1.3 or Gamma 1.5 from the tray; left-click the tray icon to toggle between Neutral and your last active profile.
- **Adjust it your way:** Edit and preview a Custom gamma curve, or simply use a preset.
- **Keep it lightweight:** No required account, advertising or app telemetry. Optional update checks are off by default.

[Portable ZIP](https://github.com/sobrilo8/ra-releases/releases/download/v0.4.2-net10-preview.1/Ra-v0.4.2-net10-preview.1-portable-win-x64.zip) · [Release notes and SHA-256 checksums](https://github.com/sobrilo8/ra-releases/releases/tag/v0.4.2-net10-preview.1) · [Send feedback](https://forms.gle/rtTrEG4AJ5EmLFn5A)

**About installation security:** Ra is currently an unsigned preview. Windows may display a security warning because it does not yet have a digital signing certificate. Only install software from sources you trust. Do not disable Windows security protections to run it.

## Install and start using Ra

1. **Download and run the Windows installer.** There is no separate .NET installation required. If you are upgrading, first quit the running copy using **Settings → Quit Ra**.
2. **Find Ra in your system tray** (expand hidden icons if necessary). Right-click to choose a preset or open Settings; left-click to toggle between Neutral and your last active profile.

The installer normally installs for the current Windows user into `%LOCALAPPDATA%\Programs\Ra`. **Start with Windows** is optional. The portable ZIP is an alternative if you prefer extracting the files manually.

## Compatibility and limitations

Ra adjusts the Windows **GDI gamma ramp**, not the monitor's physical brightness. It is not a calibration tool and does not measure physical brightness or color accuracy. Results depend on the graphics driver and display path. Some games and display modes may override gamma changes; HDR, ICC/color-management, fullscreen-game, anti-cheat and multi-monitor compatibility have not been comprehensively tested. Ra is **not claimed to be compatible with any specific game**.

When switching to Neutral or quitting normally, Ra attempts to restore the previous gamma ramp **only if it still owns its last verified change**. A crash, forced termination, or another application changing the ramp may prevent restoration.

<details>
<summary><strong>Technical details and local data</strong></summary>

- Windows 10/11 x64; C# WinForms, self-contained .NET 10.
- Gamma profiles are stored in `%LOCALAPPDATA%\Ra\state.txt`; optional automatic-update preferences in `%LOCALAPPDATA%\Ra\updates.txt`. Even the portable version writes local preferences.
- Automatic release checks are optional, disabled by default and limited to one attempt every 24 hours. No silent installer download or installation. Manual checks contact GitHub; feedback opens Google Forms only on click. See [Privacy](PRIVACY.md).
- Saved Custom control-point coordinates use four decimal places, so a reloaded curve can differ numerically from its full-precision preview. Visual impact has not been measured.
- Installer and ZIP SHA-256 checksums are published with the [0.4.2 release](https://github.com/sobrilo8/ra-releases/releases/tag/v0.4.2-net10-preview.1).
- This public repository distributes binaries and documentation, **not the private development source history**.

</details>

## Help, privacy and security

- [What changed in 0.4.2](CHANGELOG.md)
- [Privacy and network activity](PRIVACY.md)
- [Private vulnerability reporting](SECURITY.md)
- [Send feedback](https://forms.gle/rtTrEG4AJ5EmLFn5A)

## License

Ra is distributed under the [MIT license](LICENSE), with the existing Ra contributor and Vaster copyright notices. Distribution archives include applicable license and notices for bundled Microsoft .NET components.
