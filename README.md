# T3 Code Space Night

A [Catppuccin](https://catppuccin.com) theme for [T3 Code](https://github.com/pingdotgg/t3code). In dark mode the background is deep navy with pastel stars. They drift slowly and twinkle, with faint mauve and blue nebula glow. Light mode uses plain Catppuccin Latte.

## Install

```sh
t3 theme set catppuccin-space-night.json
```

This publishes the theme on your machine and switches every connected client to it. To go back, run `t3 theme clear`, or pick another theme in Settings → Appearance.

## What it does

- **Dark mode:** Catppuccin Mocha colors over a navy sky. Stars show through the conversation, the header and the sidebar. The sidebar keeps a translucent tint so it stays readable.
- **Light mode:** Catppuccin Latte colors only. No stars and no extra CSS.
- **Motion:** the sky has four fixed layers behind the app. They animate only `transform` and `opacity`, so the GPU composites them and nothing is repainted each frame. With `prefers-reduced-motion: reduce`, the stars are shown but stay still.
- **Assets:** the star fields are small inline SVGs stored as `data:` URLs. The theme loads nothing over the network.

## Notes

- Tested on T3 Code `0.1.10-nightly.20261114`. The CSS uses T3's stable selectors where they exist. It also uses `[data-slot="sidebar-inset"]` and `[data-chat-column]`, which a future release could rename.
- T3 turns off `::before`/`::after` animations while panel animations are off. This theme switches its own sky layers back on. Your panels are not affected.

## License

MIT. Catppuccin colors are from [catppuccin/palette](https://github.com/catppuccin/palette) (MIT).
