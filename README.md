# fastfetch config

My [fastfetch](https://github.com/fastfetch-cli/fastfetch) config for macOS.

<p align="center">
  <img src="preview.png" alt="preview">
</p>

## Requirements

- [fastfetch](https://github.com/fastfetch-cli/fastfetch) 2.66.0+
- [Lua 5.5](https://formulae.brew.sh/formula/lua) (`brew install lua`), used by the coloring below
- A [Nerd Font](https://www.nerdfonts.com/) for the section icons

## Install

```sh
mkdir -p ~/.config/fastfetch
cp config.jsonc ~/.config/fastfetch/config.jsonc
fastfetch
```

## Notable bits

RAM, disk, and battery each run a `lua:` format ([docs](https://github.com/fastfetch-cli/fastfetch/wiki/Format-String-Guide#lua)) so the percentage number is colored to match its bar, not just the bar itself:

```
RAM:  [ ■■■■■■■- ] 24.94 GiB / 32.00 GiB (78%)
```

Battery also shows live temperature and falls back to `(Charging)` when there's no discharge estimate:

```
Power:[ ■■■■■■■■ ] 100% (Charging) - 31.8°C
```

Weather adds the condition emoji through a wttr.in `outputFormat` override, with a short `timeout` so it fails fast offline:

```
Weather: ☁️ +63°F - Overcast (Gresham, Oregon, US)
```

Labels in the Software section (`Kernel:`, `Local IP:`, etc.) are padded to line up.

## Credits

Built on fastfetch's `examples/` presets. See the [Configuration wiki](https://github.com/fastfetch-cli/fastfetch/wiki/Configuration) for format string syntax.
