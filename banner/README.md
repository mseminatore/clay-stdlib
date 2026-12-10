# stdlib/banner

Terminal frame animation, such as an opening banner for a command-line tool.
It plays a list of frames in place, or an [ASCII Motion](https://ascii-motion.app)
JSON export with per-frame timing and colors.

## Usage

```clay norun
import("stdlib/banner")

// Frames as multi-line Strings, 80 ms apart
Banner play([" o\n/|\\", "\\o/\n |"], 80)

// An ASCII Motion export (Export -> JSON)
Banner playFile("banner.json")
```

The animation plays only when the output is an interactive terminal. When it
is piped or redirected, `TERM` is `dumb`, `CLAY_NO_ANIMATION` is set, or the
animation is wider than `COLUMNS`, the last frame is printed once, without
colors, so logs and screen readers get one clean copy. The cursor is hidden
while playing and restored afterwards, even if an error is raised.

## API

### Banner

| Method | Description |
|--------|-------------|
| `play(frames, delayMs)` | Play an Array of frame Strings, `delayMs` apart |
| `playFile(path)` | Play an ASCII Motion JSON export |
| `playAnimation(anim)` | Play an ASCII Motion export that is already parsed (a Dict) |
| `theme(map)` | Exact color overrides, `"#rrggbb"` → SGR code (`#{"#d2691e": "33"}`); other colors map to the nearest of the 16 standard terminal colors |
| `enabled(width)` | Whether an animation `width` columns wide would play |
| `plain(text)` | `text` without its escape codes |

`examples/banner_demo.clay` and `examples/banner_demo2.clay` in the Clay
repository show both styles.
