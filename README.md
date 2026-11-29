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

The accent is applied in these places:

- `theme.custom.accent` overrides the accent token inside the theme palette.
- `ui.accent` colors the highlights, borders, and navigation chrome.
- `ui.sidebar.agents.rows` / `ui.sidebar.spaces.rows` pin the `state_icon`
  to emerald via an explicit `fg`.

That last one needs explaining. Herdr does not derive per-state status colors
from `accent`; they are hardcoded as status semantics in `status_color()`:

| Agent state | Token   |
| ----------- | ------- |
| working     | `yellow` |
| blocked     | `red`    |
| done        | `teal`   |
| idle        | `green`  |
| unknown     | `overlay0` |

Vesper ships those as peach (`#ffc799`), red (`#ff8080`), teal (`#66ddcc`) and
mint (`#99ffe4`). An accent-only config therefore leaves a mint `○` for idle
agents next to an emerald `●` for working ones — two different circles in two
different greens.

Overriding the four semantic tokens works, but they are not exclusive to agent
state: `green` also colors the copy-feedback toast, the `✓ installed` marker,
and the online endpoint dot; `red` also colors error banners and attention
notices; `yellow` also backs the config diagnostic banner and the `↻`
update marker. Recoloring them turns genuine warnings emerald and destroys the
signal.

Pinning `state_icon` with `fg` instead keeps the change local to the sidebar.
The tradeoff is that all states then share one color.

The config stays on the default `ui.status_indicators = "dots"` glyphs. Note
that `dots` draws working, blocked, and done as the same filled `●`, so those
three differ only by `state_text`:

| Agent state | `dots` | `symbols` |
| ----------- | ------ | --------- |
| working     | `●`    | `◐`       |
| blocked     | `●`    | `×`       |
| done        | `●`    | `✓`       |
| idle        | `○`    | `○`       |
| unknown     | `·`    | `·`       |

If the shapes need to distinguish states again, add `state_text` to the Agent
row — it renders the literal state name and carries the meaning the color used
to:

```toml
[ui.sidebar.agents]
rows = [
  [{ token = "state_icon", fg = "#00bc7d" }, "machine", "workspace", "tab"],
  [{ token = "agent", bold = true }, "state_text"],
]
```

`fg` on a styled token is applied after the semantic color, so it wins.
Token-level styles never affect separators or row backgrounds.

