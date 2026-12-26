# Changelog

## 0.11.2

- The popout removes color codes from the output of every part of a click command, for example `a; b` or `a && b`.
- The popout shows the output of a click command that ends with `;`.

## 0.11.1

- The README and the settings hint use the DMS 2.x plugin folder, `~/.config/dms/plugins/`.
- The popout scrolls like other DMS popouts and shows a scroll bar for long output.
- Settings buttons and the icon dropdown use theme sizes.

## 0.11.0

- This version needs Dux Modular Shell (DMS, formerly DankMaterialShell) 2.0.0 or newer. If you use an older version, stay on 0.10.1.
- The plugin uses the new DMS `D*` widgets, so DMS no longer logs deprecation warnings for it.
- A new widget no longer runs a command from an old single-widget setup. It shows "No command set" until you enter a command.
- An old widget no longer comes back after you delete the last widget.

## 0.10.1

- The delete button in the widget list can now be reached with Tab and activated with Space or Enter.
- Settings icons use the theme's icon size.
- Fix the plugin id in the README's reload command.

## 0.10.0

- Honor the bar's "Maximize Widget Text" toggle so widget output scales with the rest of the bar.
- Add a per-widget "Use Tabular Numbers" option (on by default) that applies the OpenType `tnum` feature to numeric output, eliminating digit jitter on changing values.
