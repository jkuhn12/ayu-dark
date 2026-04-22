# ayu-dark

A [pi](https://github.com/badlogic/pi-mono) theme matching [Zed](https://zed.dev)'s built-in **Ayu Dark** color palette.

## Preview

This theme replicates the warm, muted tones of Zed's Ayu Dark for a consistent terminal editing experience.

| Element | Color |
|---------|-------|
| Background | `#0d1016` |
| Surface | `#1f2127` |
| Accent | `#5ac1fe` |
| Text | `#bfbdb6` |
| Keywords | `#ff8f3f` |
| Functions | `#ffb353` |
| Strings | `#a9d94b` |
| Numbers | `#d2a6ff` |
| Types | `#59c2ff` |
| Errors | `#ef7177` |

## Installation

### Manual

1. Copy `ayu-dark.json` into your pi themes directory:

   ```bash
   mkdir -p ~/.pi/agent/themes
   cp ayu-dark.json ~/.pi/agent/themes/
   ```

2. Open pi and run `/settings` → select **Theme** → **ayu-dark**.

   Or edit `~/.pi/agent/settings.json` directly:

   ```json
   {
     "theme": "ayu-dark"
   }
   ```

3. Restart pi (or run `/settings`) to apply.

## Color Sources

Colors extracted directly from Zed's built-in [`ayu.json`](https://github.com/zed-industries/zed/blob/main/assets/themes/ayu/ayu.json).

## License

Same as Zed's Ayu theme — MIT.
