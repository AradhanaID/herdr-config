# herdr-config

My [Herdr](https://herdr.dev) configuration.

## Usage

Copy `config.toml` to `~/.config/herdr/config.toml`, then reload:

```bash
herdr server reload-config
```

Validate at any time with:

```bash
herdr config check
```

## Theme

Base theme is `vesper`. The accent is **emerald** from the
[Tailwind CSS palette](https://tailwindcss.com/docs/colors) (v4), at the
`emerald-500` step — `#00bc7d`.

Tailwind v4 defines colors in OKLCH, while Herdr accepts hex, named colors, or
`rgb()`. The full emerald ramp converted to sRGB:

| Step | Hex | | Step | Hex |
| ---- | ------- | --- | ---- | ------- |
| 50  | `#ecfdf5` | | 500 | `#00bc7d` |
| 100 | `#d0fae5` | | 600 | `#009966` |
| 200 | `#a4f4cf` | | 700 | `#007a55` |
| 300 | `#5ee9b5` | | 800 | `#006045` |
| 400 | `#00d492` | | 900 | `#004f3b` |
|     |          | | 950 | `#002c22` |

`emerald-500` is used because it holds roughly 7.7:1 contrast against the dark
base background — above WCAG AA for normal text. `emerald-600` falls to about
5.2:1, and `emerald-400` reads closer to mint.

The accent is set in three places:

- `theme.custom.accent` overrides the accent token inside the theme palette.
- `ui.accent` colors the highlights, borders, and navigation chrome.
- `theme.custom.yellow` makes the sidebar agent-status icon for the *working*
  state emerald too.

That last one needs explaining. Herdr does not derive per-state status colors
from `accent`; they are hardcoded as status semantics in `status_color()`:

| Agent state | Token   |
| ----------- | ------- |
| working     | `yellow` |
| blocked     | `red`    |
| done        | `teal`   |
| idle        | `green`  |
| unknown     | `overlay0` |

So the working `●` stays yellow under an accent-only config. Overriding
`yellow` is the lever. `state_icon` can also take a flat `fg` override in the
sidebar rows, but that recolors every state at once and loses the distinction
between working, blocked, and done.

Side effect to be aware of: `yellow` is not exclusive to the working icon. It
also colors the config diagnostic banner background, the `↻` update-available
marker in Settings, and the Connecting/Reconnecting endpoint indicators. All of
those turn emerald as well.
