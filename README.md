# Flush Edges

A [Zen Browser](https://zen-browser.app/) mod for [Sine](https://github.com/CosmoCreeper/Sine) that removes the gaps and rounded corners around web content and the compact mode sidebar.

![Zen Browser with Flush Edges](image.png)

- Web content fills the window edge to edge, with square corners and no shadow
- The compact mode sidebar sits flush against the window edge instead of floating
- The top toolbar keeps its normal inset, so the window buttons don't touch the edge
- Split view keeps the gap between panes

## Install

1. Install [Sine](https://github.com/CosmoCreeper/Sine).
2. Open Zen's settings, go to **Sine Mods** and enter `eightfivezero/flush-edges` in the custom mod field.

Leave `zen.theme.border-radius` and `zen.theme.content-element-separation` at their defaults in `about:config`. Turning the mod off then restores Zen's normal look.

## Known issue

If you drag the sidebar edge to resize it in compact mode, it ends up 32px narrower than where you drop it. Zen's resize code reads the default spacing directly, and CSS can't change that. Resizing outside compact mode works normally.

## Notes

Tested with Zen 1.24.3b on macOS. Parts of this mod were written with AI.

## License

[MIT](LICENSE)
