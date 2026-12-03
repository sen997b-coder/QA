# Startup Junker: QA builds

Test builds of **Startup Junker**, a Windows app that shows the background software installed by
your hardware's vendors (motherboard, graphics card, RAM, peripherals, cooling and so on) and lets
you stop, disable and restore it.

> **These are QA builds for testing, not a public release.** Expect rough edges. The proper
> public release, with source code, comes later.

## Download

Open [**Releases**](../../releases) and download `StartupJunker-<version>-x64.msi` from the newest
release.

- Windows 10 (version 2004 or newer) or Windows 11, 64-bit.
- The app asks for administrator rights when it starts. It needs them to read and change services.

## Installing

The MSI is **not signed yet**, so Windows SmartScreen shows "Windows protected your PC".
Click **More info**, then **Run anyway**.

It installs to `C:\Program Files\Startup Junker` and adds **Startup Junker** to the Start menu.
A newer MSI upgrades the old one in place.

### Check the download (optional)

Each release lists the file's SHA-256 checksum. In PowerShell:

```powershell
Get-FileHash .\StartupJunker-0.1.13-x64.msi
```

The hash it prints must match the one in the release notes and in `SHA256SUMS.txt`.

## What it changes, and how to undo it

- **Stop until reboot** stops the item's services and programs. Nothing permanent changes.
- **Disable…** shows every step first, then records the current settings before changing anything.
- **Restore…** puts back exactly what was recorded.

The record of the original settings is kept in `C:\ProgramData\StartupJunker\baseline.v2.json`, and
logs are in `C:\ProgramData\StartupJunker\logs`. Uninstalling the app keeps that folder on purpose,
so a reinstall can still restore your settings.

Protected Windows parts are never touched: Defender, Windows Update, audio, input and anti-cheat
software. Drivers are only reported, never changed.

## Reporting a problem

In the app, open the **Errors & warnings** tab and click **Copy all**. Send that along with your
Windows version. **Save scan…** writes what the app found to a file, with your computer name and
Windows user name removed. That file lists your installed and running programs, so look through
it before you share it.

## Support

Startup Junker is free. If it helped, you can buy me a coffee:
[paypal.me/kristiaensen](https://paypal.me/kristiaensen). The **Buy me a coffee** button in the app
opens the same page in your browser.

## Licence

GPL-3.0 (see [LICENSE](LICENSE)).
