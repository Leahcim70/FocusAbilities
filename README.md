# FocusAbilities

**AI disclosure:** I am a professional software developer and use AI (Claude Code) as a development tool for this add-on. I decide how it works and test it in the game myself.

Add-on for The Elder Scrolls Online. It shows which skill to use when, as an arc of icons around your character, so you do not have to look down at the action bar.

*Deutsch: Zeigt als Bogen um den Charakter, welche Fertigkeit wann dran ist, damit man nicht auf die Aktionsleiste schauen muss.*

## What it shows

- The active bar as an arc of icons around the character, the other bar as offset icons behind it (or as small rings).
- A skill you just used is faint. Its coloured part grows as it gets closer to being due again.
- Yellow = about to run out, red = expired, green = offered (proc, Crux, low enemy health) or ultimate/potion ready.
- Only the most urgent skill is fully highlighted and pulses.
- Each skill can be given its own behaviour in the settings, for example "renew before expiry", "must always be active" or "off".

## Requirements

- ESO API version 101051 or 101052 (Update 51 or 52)
- [LibAddonMenu-2.0](https://www.esoui.com/downloads/info7-LibAddonMenu.html), version 43 or later

## Installation

Download the zip of the [latest release](https://github.com/Leahcim70/FocusAbilities/releases/latest) and unpack it, or copy this folder as `FocusAbilities` into `Documents/Elder Scrolls Online/live/AddOns/` and enable the add-on in the game.

## Commands

| Command | Effect |
| --- | --- |
| `/fa` | Open the settings |
| `/fa move` | Unlock or lock the position |
| `/fa debug` | Print the state of all slots to chat |

## Releases

Pushing a tag such as `1.0.1` builds `FocusAbilities-1.0.1.zip` and publishes it as a release. The version from the tag is written into the manifest (`Version`, and `AddOnVersion` as 10001) and into the settings panel.

```
git tag 1.0.1
git push origin 1.0.1
```

## Languages

English and German. Texts are in `lang/`; the game loads the file that matches its language on top of `lang/en.lua`.

## Code from other add-ons

None. All code was written for this add-on; see the AI disclosure at the top.
