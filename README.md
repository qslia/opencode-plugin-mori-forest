# Mori Forest for OpenCode Desktop

A calm, grey-green mung-bean forest theme for OpenCode Desktop, derived from OpenIdea's
`fgbg.mori` palette.

## Features

- Light and dark mode use the **same** Mori Forest palette.
- Command and code blocks use a muted sage green (`#9bc4a1`) instead of falling back to white.
- Syntax highlighting and muted text are tuned for contrast on the calm sage code background.

## Install

### From GitHub (recommended)

Install the plugin with OpenCode:

```sh
opencode plugin add github:qslia/opencode-plugin-mori-forest#v1.0.0
```

To follow the latest `main` branch instead of pinning a release:

```sh
opencode plugin add github:qslia/opencode-plugin-mori-forest#main
```

Then open **Settings → Appearance → Theme** in OpenCode Desktop and select **Mori Forest**, or set it in
`~/.config/opencode/cli.json`:

```json
{
  "theme": {
    "name": "mori-forest",
    "mode": "system"
  }
}
```

Restart OpenCode Desktop if the theme does not appear immediately.

### Manual install

Clone this repository into your global OpenCode plugins directory:

```sh
git clone https://github.com/qslia/opencode-plugin-mori-forest.git ~/.config/opencode/plugins/mori-forest
```

On Windows, the equivalent directory is:

```text
%USERPROFILE%\.config\opencode\plugins\mori-forest
```

You can also explicitly configure the plugin in `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "plugins": ["./plugins/mori-forest"]
}
```

## Updating

For an unpinned GitHub install that follows `main`:

```sh
opencode plugin update
```

Check installed plugins with:

```sh
opencode plugin list
```

## Theme details

The resolved light-mode token set is pinned in `init.js` and shared by both the `light` and `dark`
variants, so switching appearance mode does not change the theme colors.

Key command-block colors:

| Token | Value |
| --- | --- |
| `background-stronger` | `#9bc4a1` |
| `text-base` | `#344c38` |
| `text-text-base` | `#0e1e10` |
| `text-text-muted` | `#0b2416` |
| `syntax-keyword` | `#1d4b68` |
| `syntax-string` | `#1e5036` |
| `syntax-comment` | `#354b3e` |
| `syntax-primitive` | `#15514d` |
| `syntax-property` | `#703a1c` |
| `syntax-type` | `#574310` |
| `syntax-constant` | `#6b2f5c` |

## Credits

- Color inspiration: [OpenIdea fgbg.mori](https://github.com/xuhuafeifei/fgbg-mori)
- OpenCode Desktop: [anomalyco/opencode](https://github.com/anomalyco/opencode)

## License

MIT
