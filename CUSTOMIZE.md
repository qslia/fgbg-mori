# Customizing an installed theme

Mori is data-only: every colour lives in the JSON files under `themes/`. You can tweak an
installed copy without changing the plugin source.

## 1. Find the installed plugin

OpenIDEA installs plugins under its plugins directory, in a folder named after the plugin id and
version. On Windows, for example:

```text
%APPDATA%\ai.l0ng.openidea\plugins\fgbg.mori\<version>\
```

Inside it, the `themes/` folder contains one `*.theme.json` (UI colours) and one `*.scheme.json`
(syntax colours) per depth:

```text
themes/
  mori-soft.theme.json
  mori-soft.scheme.json
  mori.theme.json
  mori.scheme.json
  mori-deep.theme.json
  mori-deep.scheme.json
  mori-forest.theme.json
  mori-forest.scheme.json
```

## 2. Edit a token

Open the file for the depth you use with any text editor. Each entry in `tokens` maps an
OpenIDEA CSS variable to a colour. For example, to make Diff View inserted lines stronger in
Mori Forest, edit `themes/mori-forest.theme.json`:

```json
{
  "tokens": {
    "--diff-inserted": "#6fc97f",
    "--diff-deleted": "#ef8c86"
  }
}
```

Keep the file valid JSON and use supported CSS values: hex (`#rgb`, `#rrggbb`, `#rrggbbaa`),
`rgb()`, `hsl()`, `color-mix()`, `var(--other-token)`, or a plain keyword such as `italic`.
The token names and their defaults are documented in OpenIDEA's
[theme guide](https://openidea.sh/en/plugins/guides/themes).

Common files to edit:

| File | Controls |
| - | - |
| `*.theme.json` | Surfaces, borders, text, accents, VCS and diff colours |
| `*.scheme.json` | Syntax colours (`--syn-*`) |

## 3. Apply the change

Save the file, then reload the theme or restart OpenIDEA. If a change does not appear, check
that the theme is selected in **Settings > Appearance & Behavior > Appearance > Theme**, and
that no explicit overrides are set in **Settings > Editor > Color Scheme** — those layer on top
of the theme. Likewise, a custom Accent colour overrides `--accent`.

## 4. Keep your changes across updates

Edits made directly in the installed folder are local only:

- Reinstalling or updating the plugin replaces the whole installed folder and overwrites your
  changes.
- The modified files are no longer covered by the package signature. Keep a backup of your
  edited JSON files, or fork this repository and publish your own package if you want the
  customisation distributed.
- To reapply after an update, copy your saved theme files back into the new
  `plugins/fgbg.mori/<version>/themes/` folder and reload.
