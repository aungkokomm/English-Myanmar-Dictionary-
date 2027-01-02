# AKK English–Myanmar Dictionary

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.txt)
[![Downloads](https://img.shields.io/github/downloads/aungkokomm/English-Myanmar-Dictionary-/total?label=Downloads&logo=github)](https://github.com/aungkokomm/English-Myanmar-Dictionary-/releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2B-blue)](https://github.com/aungkokomm/English-Myanmar-Dictionary-/releases)
[![Android](https://img.shields.io/badge/Platform-Android%207.0%2B-brightgreen)](https://github.com/aungkokomm/English-Myanmar-Dictionary-/releases)
[![Framework](https://img.shields.io/badge/.NET-10-purple)](https://dotnet.microsoft.com/)

A fast, offline English ↔ Myanmar dictionary for Windows and Android. The full ~18 MB dictionary database is bundled with the app - no internet connection and no telemetry.

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/windows.png" alt="Windows app showing search results for 'good' and the definition pane" width="640">
  <img src="docs/screenshots/android.png" alt="Android app showing search results for 'love' with part-of-speech badges" width="220">
</p>

---

## Download

Get the latest files from the [**Releases**](https://github.com/aungkokomm/English-Myanmar-Dictionary-/releases) page:

| Platform | File | Version | Requirements |
|----------|------|---------|--------------|
| Windows  | [AkkDictionary-1.2.0-Setup.exe](https://github.com/aungkokomm/English-Myanmar-Dictionary-/releases/download/v1.2.0/AkkDictionary-1.2.0-Setup.exe) | 1.2.0 | Windows 10/11 64-bit |
| Android  | [com.aungkokomm.akkenglishmyanmar-Signed.apk](https://github.com/aungkokomm/English-Myanmar-Dictionary-/releases/download/%23Installer/com.aungkokomm.akkenglishmyanmar-Signed.apk) | 1.1.0 | Android 7.0+ |

- **Windows:** the installer upgrades an existing copy and keeps your settings.
- **Android:** version 1.1.0 is the latest Android build. Allow "Install unknown apps" for your browser or file manager, then open the downloaded APK to install it.

---

## Quick start

1. **Search** - type a word and pick it from the results list. Use the `MM→EN` toggle to search in definitions (Myanmar → English).
2. **Read** - select an entry to see its part of speech and numbered definitions.
3. **Bookmarks and tools (Windows)** - star a word to bookmark it, use the speaker button to hear it read aloud, or copy the whole entry to the clipboard.
4. **Offline** - the dictionary database is inside the app, so everything works without a connection.

---

## Features

### Windows Desktop
| Feature | Details |
|---------|---------|
| 🔍 Search | English→Myanmar and Myanmar→English (reverse) |
| 💡 Auto-suggestions | Prefix suggestions as you type; recent history on focus |
| 🔤 Fuzzy search | "Did you mean" suggestions when no exact match is found (Levenshtein) |
| 🌙 Dark mode | Instant light/dark theme switch; persisted across sessions |
| ↔ Resizable panes | Drag the splitter to resize list vs. detail; width remembered |
| 🔖 Bookmarks | Star entries; view all bookmarks with one click |
| 🔊 Text-to-speech | Read the headword aloud via Windows built-in speech engine |
| ⎘ Copy | Copy headword + POS + all definitions to clipboard |
| 📥 Import | Import dictionaries from Excel (.xlsx) or SQLite (.db) |
| ⚙️ Settings | Font family, font scale, window size persistence |

### Android
| Feature | Details |
|---------|---------|
| 🔍 Search | English→Myanmar plus a reverse search in definitions (MM→EN), with 300 ms debounce |
| 🃏 Result cards | POS colour badge + first-line definition preview |
| 📄 Detail screen | Full definition list per entry |
| 📴 Offline | Works with no internet connection |

---

## Building from Source

**Prerequisites:** .NET 10 SDK, Visual Studio 2026 (or `dotnet` CLI)

### Windows

```bash
git clone https://github.com/aungkokomm/English-Myanmar-Dictionary-.git
cd English-Myanmar-Dictionary-

# Run (debug)
dotnet run --project AkkDictionaryApp.csproj

# Release build
dotnet build AkkDictionaryApp.csproj -c Release

# Self-contained single-file EXE
dotnet publish AkkDictionaryApp.csproj -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -o publish/win-x64
```

**Build the installer** (requires [Inno Setup 6](https://jrsoftware.org/isinfo.php)):
```bash
# After publishing above
"C:\Program Files (x86)\Inno Setup 6\iscc.exe" installer/AkkDictionary.iss
```
Output: `installer/output/AkkDictionary-x.x.x-Setup.exe`

### Android

Requires JDK 17, the .NET 10 SDK and the Android workload:

```bash
dotnet workload install android
dotnet publish AkkDictionary.Android/AkkDictionary.Android.csproj -f net10.0-android -c Release -p:AndroidPackageFormat=apk
```

Output: `AkkDictionary.Android/bin/Release/net10.0-android/publish/com.aungkokomm.akkenglishmyanmar-Signed.apk`.

Pushing a `v*` tag runs `.github/workflows/android-xamarin-build.yml`, which builds the signed APK and attaches it to the GitHub release.

---

## Importing a Custom Dictionary

**From Excel**
1. Prepare a `.xlsx` file with columns: `Word`, `state` (part of speech), `def` (definition)
2. Menu → File → **Rebuild database from Excel…**

**From SQLite**
1. Menu → File → **Import from SQLite…**
2. Select your `.db` file and map the column names

---

## Project Structure

```
├── MainWindow.xaml(.cs)          # Main window - search, list, detail pane
├── SettingsWindow.xaml(.cs)      # Settings dialog
├── SqliteImportWindow.xaml(.cs)  # SQLite import dialog
├── AboutWindow.xaml(.cs)         # About dialog
├── Utils.cs                      # DB helpers, search, fuzzy, settings
├── App.xaml(.cs)                 # Application entry; loads theme
├── Themes/
│   ├── LightTheme.xaml
│   └── DarkTheme.xaml
├── Assets/
│   └── akk.ico
├── installer/
│   └── AkkDictionary.iss         # Inno Setup script
├── AkkDictionary.Android/
│   ├── AkkDictionary.Android.csproj
│   ├── MainActivity.cs           # Search list, result cards, reverse toggle
│   ├── DetailActivity.cs         # Entry detail screen
│   ├── DatabaseHelper.cs         # Reads the bundled database
│   └── Resources/                # Layouts, icons and strings
├── .github/workflows/
│   └── android-xamarin-build.yml # Builds the signed APK
├── docs/screenshots/             # README screenshots
└── dictionary.db                 # Bundled SQLite dictionary database
```

---

## Contributing

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes
4. Open a Pull Request

Please make sure the project builds without errors before submitting.

---

## Feedback

Found a bug or have a word suggestion? [Open an issue](https://github.com/aungkokomm/English-Myanmar-Dictionary-/issues). More of my apps are at [aungkokomm.github.io](https://aungkokomm.github.io/).

---

## License

[MIT License](LICENSE.txt) - © Aung Ko Ko

---

<p align="center"><sub>MIT licensed · © 2027 Aung Ko Ko · <a href="https://aungkokomm.github.io/">more of my apps</a></sub></p>
