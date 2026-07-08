# OpenCode Go Indicator

A GNOME Shell extension that displays OpenCode Go subscription usage with a circular indicator in the top panel.

## Features

- **Outer Ring** = Rolling usage (5h rolling window)
- **Inner Circle** = Weekly usage
- **Clock Hand** = Rotates around the outer ring, indicating the current rolling window progress (0% start → 100% reset)
- **Popup Menu** = Shows exact percentages for rolling/weekly/monthly usage, reset countdowns, and a manual refresh button
- Click the indicator to open the menu

## Configuration

1. Open the extension preferences.
2. Set the **Usage URL** to your OpenCode Go workspace usage page (e.g. `https://opencode.ai/workspace/wrk_xxx/go`).
3. Set the **Cookie (auth)** — copy the `auth` cookie value from your browser's developer tools (Network tab → request headers → Cookie → extract `auth=...` value).
4. Configure colors, sizes, position, and update interval as desired.

## Installation

```bash
make all
./package.sh
# Install the zip via GNOME Extensions Manager or:
gnome-extensions install go-usage.zip
```

## License

See [LICENSE](LICENSE).