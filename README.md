# Steam Multitool

<img src="docs/logo.png" width="96" alt="Steam Multitool logo">

Windows desktop app for your Steam client (formerly Steam Stopper). It is **not** a crack, Steam emulator or DRM bypass.

## Download

- [Installer (.msi)](https://github.com/V3rkku1/steam-stopper/releases/latest/download/SteamStopper.msi) (recommended)
- [Portable (.zip)](https://github.com/V3rkku1/steam-stopper/releases/latest/download/SteamStopper-portable.zip)

Needs 64-bit Windows 10 or 11. Windows asks for administrator rights, because firewall and DNS changes need them.

## What it does

| Page | |
|---|---|
| **Control** | Block or restore Steam's internet |
| **Downloads** | Shut down, sleep or lock the PC when downloads finish |
| **Bond** | Use two internet connections at once for faster downloads |
| **Fetch** | Download manager that uses all your connections |
| **Routes** | Pick which connection each app uses |
| **DNS** | Find and switch to the fastest DNS |
| **Library** | See installed games and sizes, back up config |
| **Clean / Organize** | Remove junk, sort your Downloads folder |
| **Apps** | Install or remove 56 common apps |
| **Games / Emulators** | Your own game files in one library, with emulators kept up to date |

Games, BIOS, keys and firmware are not included.

## What's new in 2.5.21

- **New console mode** (F11 or the controller icon in the title bar): a fullscreen home screen with your box art as the background, a tab per console, details and more games from the same console, and a control center. Works with a controller, the keyboard or the mouse.
- Needs the Microsoft Edge WebView2 Runtime, which comes with Windows 10 and 11.

Older versions: [changelog](CHANGELOG.md)

## Build

Needs the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0).

```bat
run.bat     :: run
pack.bat    :: build the packages into dist\
```

How each page works and how to release: [GUIDE.md](GUIDE.md)

## License

[MIT](LICENSE)
