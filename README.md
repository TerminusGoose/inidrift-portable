# quick-open-dialog

Standalone open/save dialog for people who type paths instead of clicking through trees.

## What it does

- Type a path or a fragment, get matches from the current folder plus recents.
- `Ctrl+L` focuses the path field, `Alt+↑` goes one level up, `Enter` returns the full path to stdout.
- Recent folders kept in `%APPDATA%\quick-open\recent.txt`, pruned to 40 entries.
- `--filter "*.psd;*.png"` limits the listing.

## Usage

1. Call `quick-open.exe --start "D:\work"` from any script or shortcut.
2. Type, pick, `Enter` — the chosen path is printed to stdout and copied to the clipboard.
3. Bind it to an editor macro if the built-in dialog annoys you.

## Notes

- ~900 KB, .NET 8 x64, no installer.
- UNC paths supported, mapped drives resolved through the current session.
- No shell extension: it is a separate window, nothing is injected into Explorer.

## License

MIT
