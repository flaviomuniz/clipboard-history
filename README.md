
![ClipboardHistory Icon](icon.jpeg)
# ClipboardHistory

An open-source, lightweight clipboard history manager for macOS (Apple Silicon and Intel).

## Features

- **Clipboard History** - Keeps a history of everything you copy (up to 200 items)
- **Search** - Quickly find items in history
- **Images** - Copied images (screenshots, Preview, a browser's Copy Image) are saved too. Each row shows a thumbnail with a caption like "Image · 1200 × 800 · 2.3 MB", and search matches the caption
- **Source App** - Each item shows the icon of the app it was copied from. Hover over it to see the app's name. Items from an unknown or uninstalled app get a dashed placeholder
- **Persistent Storage** - History is saved to disk and survives app restarts
- **Auto-Paste (opt-in)** - Paste the picked item straight into the app you were using. Needs Accessibility access
- **Launch at Login** - Option to start automatically when you log in
- **Ignore Apps** - Choose apps (password managers by default) whose copies are never saved
- **Size Limit** - Text copies over 100 KB aren't saved. You can change the limit or turn it off in Settings. Lowering it offers to delete the saved items over the new limit
- **Image Size Limit** - Images over 10 MB aren't saved. It has its own setting, Max Image Size, from 1 MB to 50 MB or No limit. Lowering it offers to delete the saved images over the new limit
- **Global Shortcut** - Open history from anywhere with ⇧⌘V (Cmd+Shift+V), changeable in Settings
- **Keyboard Navigation** - Move through the list with ↑ ↓, copy with Return or ⌘1 to ⌘9, delete with ⌘⌫ or ⌘⌦, open Settings with `⌘,`, close with Esc
- **Settings** - Configurable history limit, max text size, max image size, launch at login, keyboard shortcut, ignored apps, clear history
- **Menu Bar App** - Lives in your menu bar, out of the way
- **Lightweight & Fast** - Single-file Swift app, minimal resource usage
- **Privacy First** - All data stored locally, nothing sent anywhere

## Installation

### Requirements
- macOS 13.0 (Ventura) or later

### Build from Source

1. Clone the repository:
```bash
git clone https://github.com/flaviomuniz/clipboard-history
cd clipboard-history
```

2. Build the app:
```bash
chmod +x build.sh
./build.sh
```

3. Install the app:
```bash
cp -r ClipboardHistory.app /Applications/
```

If you use Paste after copying, macOS ties its Accessibility permission to the exact build, so every `./build.sh` drops it. After a rebuild, allow ClipboardHistory again in System Settings > Privacy & Security > Accessibility (remove the old entry first if it's still listed), then quit and reopen the app. macOS only picks up the new permission after a relaunch.

## Usage

1. **Copy** - Use Cmd+C normally to copy any content
2. **Open History** - Click the clipboard icon in the menu bar
3. **Paste** - Click "Copy" on any item, or the item itself, to put it back on your clipboard. It moves to the top of the list. With Paste after copying on in Settings, picking an item also pastes it
4. **Search** - Type in the search box to filter items
5. **Delete** - Click the trash icon to remove individual items
6. **Settings** - Click the gear icon, or press `Cmd+,` while the history is open, to configure preferences

You can also press Cmd+Shift+V in any app to open or close the history. While ClipboardHistory is running, this replaces "Paste and Match Style" in other apps. If you use that, pick another shortcut in Settings.

### Keyboard

The search box has focus when the history opens, so you can type to filter right away.

- **↑ / ↓** - Move the highlight. Nothing is highlighted when the history opens, so the first ↑ or ↓ highlights the first item.
- **Return** - Copy the highlighted item and close the history. Then paste with Cmd+V.
- **Cmd+1 to Cmd+9** - Copy the item with that number (shown on the first nine rows).
- **Cmd+Delete or Cmd+Forward Delete** - Delete the highlighted item. Forward Delete is fn+Delete on a laptop keyboard. This only works after you move into the list with ↑ or ↓. When the list doesn't have keyboard focus, Cmd+Delete deletes back to the start of the line in the search field.
- **`Cmd+,`** - Open Settings.
- **Esc** - Close the history.

With Paste after copying on in Settings, Return and Cmd+1 to Cmd+9 also paste the item into the app you were using.

## How It Works

ClipboardHistory monitors your system clipboard every 0.5 seconds. When it detects a new text copy, it saves it to a local JSON file at `~/Library/Application Support/ClipboardHistory/history.json`. The history persists across app restarts and system reboots. Text copies over the size limit (100 KB by default, changeable in Settings) are skipped entirely, so every saved text pastes back exactly as it was copied.

Copied PNG and TIFF images are stored as PNG files in the `images/` folder next to `history.json`, and they paste back as PNG. Images over the image size limit (10 MB by default, changeable in Settings) are skipped, not shrunk. Copying the same image again doesn't add a second row. An image is saved when the copy has no text, or when its only text is a single link (as with a browser's Copy Image), and the copy has no rich text or file. Any other copy that holds text saves the text. Copying a file in Finder still saves its name.

Only one copy of the app runs at a time. A second copy shows a message and quits.

Copies marked as passwords by password managers are never saved, and copies from ignored apps are skipped, images included. When an app doesn't say where a copy came from, the source is guessed from the frontmost app, so source-app detection is best-effort. For those copies the icon is a guess too, so a copy made in the background, or right before you switch apps, can show the wrong app. The password marker is the main protection.

## Project Structure

```
ClipboardHistory/
├── ClipboardHistorySimple.swift    # Main app (single-file)
├── build.sh                        # Build script
├── create_icon.swift               # Icon generation script
├── ClipboardHistory.icns           # App icon
├── images/                         # Screenshots
├── docs/                           # GitHub Pages site
├── .github/                        # CI workflow, issue and PR templates
├── LICENSE                         # MIT License
├── CONTRIBUTING.md                 # Contribution guidelines
├── CODE_OF_CONDUCT.md              # Contributor Covenant
├── SECURITY.md                     # How to report vulnerabilities
└── README.md                       # This file
```

## Privacy & Security

- All data is stored locally on your Mac
- No network requests, no analytics, no telemetry
- Completely open-source for auditing
- Copies marked as passwords and copies from ignored apps are skipped for images too
- History stored at `~/Library/Application Support/ClipboardHistory/`, with saved images in its `images/` folder
- Accessibility access is only requested if you turn on Paste after copying, and is used only to send Cmd+V to the app you were using

## Roadmap

- [x] Global keyboard shortcut (e.g. `Cmd+Shift+V`) to open history
- [ ] Rich text support
- [x] Keyboard navigation (arrow keys + Enter to copy)
- [x] Auto-paste into the previous app (opt-in)
- [ ] Configurable history expiration
- [ ] Homebrew cask for easy installation
- [ ] Code snippets support with syntax highlighting
- [ ] Categories and tags for organization

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines. This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md).

## License

This project is open-source under the [MIT License](LICENSE).

## Support

- **Issues**: [GitHub Issues](https://github.com/flaviomuniz/clipboard-history/issues)
- **Security**: see [SECURITY.md](SECURITY.md) to report a vulnerability privately

## Credits

Developed by [@flaviomuniz](https://github.com/flaviomuniz)
