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
- `theme.custom.mauve` colors the focused space's branch line emerald.
- `ui.sidebar.agents.rows` / `ui.sidebar.spaces.rows` pin `state_icon` to
  emerald via an explicit `fg`.

Three of those deserve explanation.

**Why `mauve` rather than a `branch` override.** Token-level `fg` is static:
`apply_token_style` applies it unconditionally, and neither `SidebarTokenRule`
nor the token context exposes focus. Pinning `branch` would therefore paint
every space's branch emerald. The focus-dependent color comes from
`secondary_style`, which resolves to `mauve` when the space is focused and
`overlay0` when it is not — so recoloring `mauve` turns only the focused branch
emerald and leaves unfocused ones dim gray.

`mauve` is used in exactly three places, all verified against the v0.9.5
source: that focused branch/tab line, the keybind hints in the help overlay,
and the `RESIZE` mode badge. The first is the one you see constantly; the
other two are transient overlays.

**Why `git_status` is left alone.** It defaults to `green` for the ahead count
and `red` for behind, and it is only shown when a repo has diverged. A `fg`
override would collapse both arrows into a single color and lose that
distinction.

**Why space rows carry a conditional `state_text`.** Pinning `state_icon` to a
single color erases the difference between working, blocked, and done — under
`dots` all three are the same `●`. Agent rows keep a second line of text to
describe themselves, but space rows have no equivalent, so the state has to go
somewhere else.

Space rows use `state_text` with ordered rules: `blocked` and `done` match
first and keep the token visible, and a final `contains = ""` catch-all hides
it for every other state. Because a resolved row with no visible tokens is
dropped (`(!resolved.is_empty()).then_some(...)`), idle and working spaces keep
their normal height while blocked and done spaces grow one extra line.

The label deliberately keeps its semantic color — red for blocked, teal for
done — rather than being pinned to emerald. That is the one place where the
distinction carries more value than the uniformity, and it is what makes a
space's completion state readable again.

Herdr does not derive per-state status colors from `accent`; they are
hardcoded as status semantics in `status_color()`:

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

Pinning `state_icon` with `fg` keeps the change local and leaves the semantic
tokens intact for real warnings. The one side effect is that all agent states
now share one color, so color no longer distinguishes them.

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

