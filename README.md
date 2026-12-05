# Dual Battery Power

Omarchy's built-in Power widget, changed to show **each battery on its own** for laptops with two batteries, such as the ThinkPad T480 (internal BAT0 plus removable BAT1).

![Dual Battery Power panel](preview.png)

On dual-battery laptops, the built-in widget shows one battery icon. Its panel takes the percentage, size, health and cycle count from the first battery only. This plugin fixes that and keeps everything else the built-in widget does.

## What it shows

- **On the bar:** one icon per battery, each with its own level and its own charging bolt. Right-click shows or hides each battery's percentage, to the right of its icon.
- **Panel header:** the true combined charge of both batteries.
- **A section for each battery:** its state (charging, discharging, not charging, fully charged), a charge bar with the charge-limit mark, and its size, health, cycle count, time left or time to full, and power draw.
- **The rest of the built-in panel, unchanged:** last sleep, 24-hour battery history, battery saver (charge limit and one-time top-up), the power profile picker, keyboard navigation and the existing keybinding.

BAT0 and BAT1 are labelled *Internal* and *Removable*, the ThinkPad layout. Any other battery is shown by its kernel name. On a laptop with a single battery, the widget works like the built-in one.

## Install

```bash
omarchy plugin add https://github.com/riegojerey/omarchy-dual-battery-power --enable
```

Installing it replaces the built-in Power widget in the same place on the bar. To show the percentages straight away:

```bash
omarchy bar set io.github.riegojerey.dual-battery-power showPercentage true --json
```

## Remove

```bash
omarchy plugin remove io.github.riegojerey.dual-battery-power
```

Removing it puts the built-in Power widget back. To bring the built-in back without removing this plugin, run `omarchy plugin disable io.github.riegojerey.dual-battery-power`.

## Requirements and dependencies

- Omarchy 4.6 (Quattro) with the Omarchy shell. Tested on Omarchy 4.6.0 with Quickshell 0.3.2.
- No extra packages. It uses the UPower and power-profiles-daemon services that Omarchy already runs, and the `omarchy-battery-status`, `omarchy-battery-limit`, `omarchy-powerprofiles-*` commands that ship with Omarchy.
- It reads each battery's cycle count from `/sys/class/power_supply/BAT*/cycle_count`, and the battery history Omarchy keeps in `~/.local/state/omarchy/battery/usage.json`. It only reads that file and never writes to it.
- It makes no network requests and doesn't change your configuration, apart from the usual bar entry when you enable it.

## Notes

- This is a modified copy of Omarchy's built-in `omarchy.power` widget. It doesn't pick up later Omarchy changes to that widget automatically.
- Tested on a ThinkPad T480 running Omarchy 4.6.0. Reports from other dual-battery laptops are welcome as issues.
- The plugin's own strings (*Internal*, *Removable*, *Cycles*, ...) are in English only, in `i18n/en.json`. Everything else follows your Omarchy language. Translations are welcome.

## License

MIT, see [LICENSE](LICENSE). Based on Omarchy's Power widget, © David Heinemeier Hansson, MIT.
