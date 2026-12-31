<div align="center">

# hyprland-ultrawide-stream

**Stream from a 32:9 or 21:9 monitor without giving up your ultrawide**

One keybind (or script) turns your Hyprland desktop into a streaming space:

Clean **16:9** frame in the middle, your tools on the sides

</div>

I use it on my personal dotfile too, if you want example with integration : https://github.com/Times-Z/dotfiles

---

## Demo

https://github.com/user-attachments/assets/8a6aecdc-d9cb-437c-8dca-44b897ac1975

<p align="center"><i>SUPER + SHIFT + S → everything snaps into place. Press again → everything goes back.</i></p>

---

## The problem

Your viewers watch on 16:9 screens.
A 32:9 or 21:9 screen (common 7680×2160, 5120x1440, 3440x1440) capture shows up as a thin strip with black bars, and cropping by hand means your game, OBS and chat keep fighting over space

## The solution (at least, one of)

A temporary `stream` workspace with a fixed layout:

```
                         32:9 · 5120x1440
 ┌────────────┬────────────────────────────────┬────────────┐
 │            │                                │    OBS     │
 │   Twitch   │            GAME                │            │
 │   Stream   │        2560 x 1440             ├────────────┤
 │  Manager   │     (16:9, what you capture)   │   Music    │
 │            │                                │            │
 └────────────┴────────────────────────────────┴────────────┘
    1280 px               2560 px                  1280 px

                         21:9 · 3440x1440
       ┌────────────┬─────────────────────┬────────────┐
       │            │                     │    OBS     │
       │   Twitch   │       GAME          │            │
       │   Stream   │    1920 x 1080      ├────────────┤
       │  Manager   │  (16:9, centred)    │   Music    │
       │            │                     │            │
       └────────────┴─────────────────────┴────────────┘
           760 px          1920 px            760 px
```

## Features

|   |   |
|---|---|
| **One toggle** | `SUPER + SHIFT + S` turns stream mode on and off |
| **Any app, any slot** | Put whatever you want in the side slots (stream manager, chat, OBS, music...), or leave them empty |
| **Auto launch & snap** | Slot apps start if they aren't running, and drop into their slot |
| **Fake fullscreen** | The game *thinks* it's fullscreen but stays in its 16:9 frame, so your side panels never get covered (it's fake, but it help to configure games output) |
| **Bar auto hide** | Your bar disappears on the stream workspace and comes back when you leave |
| **float clamp** | Keeps floating windows on screen, magnetic centring, remembers positions |
| **Zero dependencies** | Pure lua using Hyprland's built-in API: no scripts, no `jq`, no plugin, no daemon |

---

## Installation

> **Requires** Hyprland 0.55+ with the **lua config** (`hyprland.lua` / `hl.*` API).

That's it: no other dependency

In your hyprland config:

```lua
require("config.float-clamp")    -- optional
require("config.stream-layout")
```

Reload Hyprland, press `SUPER + SHIFT + S`, enjoy

## configuration

Everything lives in the `CONFIG` table at the top of [`stream-layout.lua`](stream-layout.lua).

<details>
<summary><b>Show all options</b></summary>

| Key            | Default               | Description |
|----------------|-----------------------|-------------|
| `preset`       | `"32:9"`              | `"32:9"` (5120x1440, game 2560x1440) or `"21:9"` (3440x1440, game 1920x1080). Add your own in `PRESETS` if needed |
| `monitor`      | `"DP-1"`              | Monitor name (`hyprctl monitors`) |
| `keybind`      | `"SUPER + SHIFT + S"` | Toggle key |
| `workspace`    | `"stream"`            | Name of the temporary workspace |
| `right_split`  | `898`                 | Height of the top-right slot; the bottom-right one gets the rest |
| `left`         | Twitch stream manager (Brave) | App for the left column, or `false` |
| `top_right`    | OBS                   | App for the top-right slot, or `false` |
| `bottom_right` | Sone                  | App for the bottom-right slot, or `false` (top-right then takes the full height) |
| `game_classes` | `gamescope`           | Window classes treated as the game (`hyprctl clients`) |
| `bar`          | Wayle                 | Hide/show commands (`%s` = monitor), or `false` |
| `float_clamp`  | `"config.float-clamp"`| Module path, optional |

</details>

### Slots

Each side slot takes any app:

```lua
left = {
    class  = "chatterino",      -- window class (`hyprctl clients`), exact match
    title  = nil,               -- optional: title must contain this text
    launch = "chatterino",      -- optional: started if not already open
    close  = true,              -- optional: closed on exit if the mode launched it
},
bottom_right = false,           -- leave this slot empty
```

For anything more specific, use `match = function(w) return ... end` instead of `class` / `title`.

Toggle from a script or a Stream Deck:

```sh
hyprctl dispatch 'require("config.stream-layout").toggle'
```

## OBS setup

Add a **screen capture** source and crop it to the game frame:

| Preset | Crop left / right | Crop top / bottom | Result |
|--------|-------------------|-------------------|--------|
| 32:9   | 1280              | 0                 | 2560x1440 |
| 21:9   | 760               | 180               | 1920x1080 |

## License

This project is licensed under the **GNU general public license v3.0**

See the full text in [LICENSE](LICENSE).
