# 🐱 Pokefetch

A lightweight, portable shell script that displays a randomly generated Pokémon sprite alongside your system fetcher information (like `fastfetch`), dynamically sizing and centering the sprite. 🚀

Compatible with both **Linux** 🐧 and **macOS** 🍎.

## ✨ Features

- **🔄 Auto-Regeneration**: Checks the height and width of each randomly picked Pokémon. If the sprite is too tall or too wide to fit the layout, it automatically regenerates another until it finds one that fits perfectly.
- **🎯 Dynamic Centering**: Automatically calculates top, left, and right padding to keep the sprite visually centered next to your fetcher output.
- **⚡ Cross-Platform Compatibility**: Fully compatible with macOS's default Bash 3.2+ and BSD utilities (uses portable `sed` SGR stripping and `en_US.UTF-8` locale-aware `awk` for counting Unicode widths).

## 📦 Prerequisites

- **[fastfetch](https://github.com/fastfetch-cli/fastfetch)** 📊: The system information tool (customizable to other fetchers).
- **[pokego](https://github.com/rubiin/pokego)** 👾: Used to retrieve Pokémon names and sprites.

## 🛠️ Installation

1. Clone or copy the script to your machine.
2. Make it executable:
   ```bash
   chmod +x pokefetch
   ```

## ⚙️ Configuration

You can customize the maximum width of the Pokémon sprite by setting the `PF_WIDTH` environment variable (defaults to `32`):

```bash
PF_WIDTH=40 ./pokefetch
```

To use a different fetcher or modify the flags, edit the `fetch` function at the top of the script:

```bash
fetch() {
  fastfetch --logo none "$@"
}
```
