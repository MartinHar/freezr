# Freezr

A fast, free screenshot and annotation tool for macOS and Windows, made for bug reports.

![Freezr: a checkout page marked up with numbered steps, a highlight, an arrow, a note and blurred card details, with the Arc toolbar open under the selection](images/freezr.png)

Press a hotkey and the screen freezes. Select an area, mark it up, then copy or save it.
No account, no upload, no internet needed.

## What it does

- **Freeze and select:** menus and hover states stay put while you select. Pixel-exact sizes,
  a magnifier (`Z`), arrow keys to nudge, drag the border to move the area.
- **Annotate:** arrow, rectangle, ellipse, pen, highlighter, text, numbered steps, blur,
  redaction, pixel ruler and colour picker. Undo and redo.
- **Copy text** from the screen (new in 1.1): press ⌥⇧T and every word gets a light
  highlight. Drag over the words you want, like in a document, and copy them. Text side by
  side (table columns, sidebars) stays apart. Works on a selected area too. Recognition runs on
  your computer with the system's own engine (macOS Vision, Windows OCR).
- **Capture one window** (new in 1.1): press ⌥⇧W, point at a window and click.
- **Copy or save** as PNG or JPG in one keystroke.
- **Scrolling capture** of long pages and **GIF recording** of an area.
- **History** of recent captures, also in the menu bar.
- **Your look:** three toolbar styles and an accent colour (Settings → Appearance).
- **Private:** no account, no telemetry, no network requests. Freezr never uploads your captures.

## Privacy

- **Blur and Redact** remove what is under them from the image you copy or save. Since 1.1.1 a
  blur keeps only one rough average colour of the area. If you blurred passwords or numbers with
  an older version, blur them again.
- **History is stored unencrypted** on your computer for 30 days, so other programs you run may
  be able to read it. Change how long, clear it, or turn on **Don't keep history** in
  Settings → History.
- **Copied images are on the system clipboard**, where clipboard managers can read them. Your
  system may also share the clipboard with your other devices (Apple's Universal Clipboard,
  Windows clipboard sync).

## Copy text from the screen

![Freezr reading the text of a checkout page: every word has a light highlight, and the order summary is selected with a Copy button beside it, while the payment form next to it is not](images/text.png)

1. Press **⌥⇧T** (Windows: **Alt+Shift+T**). The screen freezes and Freezr reads the text on it.
2. Drag from the first word you want to the last one. Shift-click extends the selection,
   double-click selects a line, ⌘A selects everything.
3. Press **⌘C** (or Enter, or click **Copy**), then paste anywhere.

Already selected an area? Click **Select text** in the toolbar (or press ⌥⇧T) to pick words
inside it only; Esc takes you back. **⇧⌘C** (Windows: **Ctrl+Shift+C**) copies all the text of the
area at once, and History can copy the text of earlier captures. Redacted or blurred text is never
copied.

## Capture one window

![Freezr in window mode: the browser window under the pointer is outlined with its size, 2120 × 1180](images/window.png)

Press **⌥⇧W** (Windows: **Alt+Shift+W**) and move the pointer: the window under it is
outlined. Click to select exactly that window, then annotate, copy or save as usual. You can
still drag an area instead. A normal capture (⌘⇧X) never outlines windows.

## Download

Get the installer from the **[latest release](https://github.com/MartinHar/freezr/releases/latest)**:

| Your computer                            | File                             |
| ---------------------------------------- | -------------------------------- |
| Mac with Apple silicon (M1 and later)    | `Freezr_<version>_aarch64.dmg`   |
| Mac with an Intel processor              | `Freezr_<version>_x64.dmg`       |
| Windows 10 (1903 or later) or 11, 64-bit | `Freezr_<version>_x64-setup.exe` |

Requires macOS 14 or later. Each release also has `SHA256SUMS.txt` to check the downloads.

### macOS

1. Open the `.dmg` and drag **Freezr** into **Applications**, then open it.
2. Freezr is not notarized by Apple, so the first time macOS blocks it. Click **Done**, then
   go to **System Settings → Privacy & Security** and click **Open Anyway**. Or run:
   `xattr -dr com.apple.quarantine /Applications/Freezr.app`
3. Allow **Screen Recording** when asked, then quit and reopen Freezr. macOS asks again after
   each update.

Freezr lives in the menu bar.

### Windows

Run the installer. If SmartScreen says "Windows protected your PC", click **More info →
Run anyway**. Freezr lives in the system tray. The Windows build has not yet been tried on a
real PC; please report problems.

## Shortcuts

| Action            | macOS | Windows      |
| ----------------- | ----- | ------------ |
| Capture an area   | ⌘⇧X   | Ctrl+Shift+X |
| Copy text         | ⌥⇧T   | Alt+Shift+T  |
| Capture a window  | ⌥⇧W   | Alt+Shift+W  |
| Scrolling capture | ⌥⇧S   | Alt+Shift+S  |
| Record a GIF      | ⌥⇧R   | Alt+Shift+R  |
| Open History      | ⌥⇧H   | Alt+Shift+H  |

While capturing: ⇧⌘C copies the text of the selection, ⌘C copies the image. Press `?` to see every shortcut. Change them in Settings → Shortcuts.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/MartinHar/freezr/issues/new/choose).
Security problems: see [SECURITY.md](SECURITY.md).

## License

Freezr is free to download and use, but it is not open source: see [LICENSE](LICENSE).
It includes open source components listed in [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
