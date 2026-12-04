# Islands Dark for Herdr

A dark theme for the [Herdr](https://herdr.dev) desktop app, inspired by the Islands look of JetBrains IDEs: panes sit
as islands on a darker frame, with the Islands terminal palette and the Islands panel, text and accent colours.

![Islands Dark palette](docs/palette.svg)

## Install

```sh
mkdir -p ~/.config/herdr-app/themes
curl -fsSL https://raw.githubusercontent.com/jaycverg/herdr-islands-theme/main/themes/islands-dark.json \
  -o ~/.config/herdr-app/themes/islands-dark.json
```

Herdr lists files in `themes/` by itself. Pick **islands-dark** in Settings → Look or the command palette, or run:

```sh
herdr-app do app.theme '{"name":"islands-dark"}'
```

If you use a non-default Herdr home (`HERDR_APP_HOME`), put the file in its `themes/` folder instead.

## Where the colours come from

- **Terminal** (background, text, selection, cursor, the 16 ANSI colours): the Islands Dark terminal palette, the
  same values as the `terminal.*` colours of the VS Code port below.
- **Panels, text and accent** (`colors`): mapped from the VS Code port's workbench colours, for example `popover` from
  `menu.background`, `border` from `sideBar.border`, `input` from `input.border`, `solid` and `ring` from `button.background`.
- **Three departures from the VS Code port**: the sidebar and bars (`chrome`) sit on a darker `#0f1012` frame, so panes
  read as islands; the selected row is blue (`#2a4371`) so it stands apart from hover; and `accent` is a quiet grey
  (`#38393d`), so the focused pane's border is a soft line rather than a bright blue one.

## Credits

Colour values are taken from [Islands Theme for VS Code](https://github.com/guxiaohui/islands-theme) by guxiaohui
(MIT), a port of the Islands themes from JetBrains IDEs. This project is not affiliated with or endorsed by JetBrains.

## License

MIT, see [LICENSE](LICENSE).
