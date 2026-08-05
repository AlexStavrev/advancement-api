# advancement-api

An API hook for [UltimateAdvancementAPI](https://modrinth.com/plugin/ultimateadvancementapi).

## Install
```
/package install https://github.com/AlexStavrev/advancement-api
```

### Dependencies
* [skript-reflect](https://github.com/SkriptLang/skript-reflect)
* [oopsk](https://github.com/sovdeeth/oopsk)
* [UltimateAdvancementAPI](https://modrinth.com/plugin/ultimateadvancementapi)
* [Hippo](https://github.com/Pesekjak/Hippo)

### Tested On

Server Version: 26.1.2-72-1a6b910 (MC: 26.1.2) \
Skript Version: 2.15.3 \
[skript-reflect](https://github.com/SkriptLang/skript-reflect): v2.6.3 \
[oopsk](https://github.com/sovdeeth/oopsk): v1.0-beta2 \
[UltimateAdvancementAPI](https://modrinth.com/plugin/ultimateadvancementapi): 2.8.0
[Hippo](https://github.com/Pesekjak/Hippo): 1.3.1

## Features

### Register Advancements
Register tabs of advancements easily with a single function call.

* **Struct Schemas:** Uses [oopsk](https://github.com/sovdeeth/oopsk) structs to make creating advancements easy (`AdvancementTab`, `AdvancementRoot`, `AdvancementStruct`, and `AdvancementDisplay`).
* **Frame Typings:** Frames can be used like this: `{-uaapi::frames}->CHALLENGE`, `GOAL`, or `TASK`.
* **Visibilities:** Frames can be used like this: `{-uaapi::visibilities}->DEFAULT`, `HIDDEN`, or `PARENT_GRANTED`. Hidden will only show when its completed, parent granted will only show once its parent is completed.
* **Registration Function:** 
  * `uaapi_register_tab(tab: AdvancementTab struct)` — Automatically handles the tab and parent-child advancement creation from your struct layout. (Examples in the next section)

### Tab & Progress Management
Functions to manipulate and track player progression.

* `uaapi_update_tabs(players: players = all players)` — Refreshes and shows active tabs for the specified players, e.g. when registering a new tab. Already automatically done on join.
* `uaapi_has_advancement(player: offlineplayer, advancementId: string) :: boolean` — Checks if a player has fully completed a specific advancement.
* `uaapi_get_progress(player: offlineplayer, advancementId: string) :: integer` — Gets a player's current numerical progress on an advancement.
* `uaapi_set_progress(player: offlineplayer, advancementId: string, progression: integer)` — Set a player's exact progress value.
* `uaapi_increment_progress(player: offlineplayer, advancementId: string, amount: integer)` — Safely add progress to a player's current value.

### Data & Player Lifecycle
Utilities to inspect advancement schemas and manage player data loading.

* `uaapi_get_max_progress(advancementId: string) :: integer` — Returns the maximum progression threshold required for a given advancement.
* `uaapi_get_custom_advancements(include_roots: boolean = false) :: strings` — Returns a list of all active registered custom advancement IDs.
* `uaapi_get_advancement(advancementId: string) :: AdvancementStruct struct` — Reconstructs and returns an `AdvancementStruct` from an active advancement ID.
* `uaapi_is_playerdata_loaded(player: offlineplayer) :: boolean` — Checks if a player's profile data has finished loading.
* `uaapi_load_playerdata(player: offlineplayer)` — Explicitly queues a player's advancement data to load.
* `uaapi_unload_playerdata(player: offlineplayer)` — Unloads a player's advancement data from memory.

### Visuals & Vanilla Adjustments
Cosmetic tweaks and vanilla behavior overrides.

* `uaapi_display_custom_toast(player: player, icon: item, title: string, frame: object)` — Instantly flashes a standalone custom toast notification to a player without needing a registered advancement grid.
* `uaapi_disable_vanilla_advancements()` — Disables all default Minecraft vanilla advancements.
* `uaapi_disable_vanilla_recipe_advancements()` — Disables only vanilla recipe unlocking advancements.

### Events
* **`on advancement progression update`:** Fires when a player's progress changes:
  * `event-advancement-id` *(String)*
  * `event-progression` *(Integer)*
  * `event-past-progression` *(Integer)*
* **`on advancement player data load`:** Fires when player data either finishes loading or encounters an error:
  * `event-loaded-successfully` *(Boolean)*
  * `event-error` *(String)*

## Examples

### Register Tab
This is a basic example, a lot of this can be automated, for example helper functions to create advancements with only the bare minimun information needed. For example to automatically handle `x` and `y`, or always befault `showToast` and `announceToChat` if they are always the same.
```applescript
on load:
    # Root
    set {_rootDisplay} to AdvancementDisplay struct instance:
        icon: stone
        title: "&4Example Tab"
        frame: {-uaapi::frames}->GOAL
        showToast: false
        announceToChat: false
        x: 0
        y: 1
        description: "&7An example %nl%&7root node"
    set {_root} to AdvancementRoot struct instance:
        id: "example_root"
        display: {_rootDisplay}
        texture: "textures/block/white_concrete.png"

    # list of advancements
    set {_display} to AdvancementDisplay struct instance:
        icon: dirt
        title: "&eExample Advancement"
        frame: {-uaapi::frames}->TASK
        showToast: true
        announceToChat: true
        x: 1
        y: 0
        description: "&7An example advancement 1"
    set {_advancements::1} to AdvancementStruct struct instance:
        id: "example_advancement"
        display: {_display}
        parent: "example_root"

    set {_display} to AdvancementDisplay struct instance:
        icon: dirt
        title: "&eExample Advancement 2"
        frame: {-uaapi::frames}->TASK
        showToast: true
        announceToChat: true
        x: 2
        y: 1
        description: "&7An example advancement 2"
    set {_advancements::2} to AdvancementStruct struct instance:
        id: "example_advancement_2"
        display: {_display}
        parent: "example_advancement"
        visibility: {-uaapi::visibilities}->PARENT_GRANTED # visibility example

    # ...

    # tab
    set {_customTab} to AdvancementTab struct instance:
        id: "custom_example"
        root: {_root}
        advancements: {_advancements::*}

    uaapi_register_tab({_customTab})
    uaapi_update_tabs()
```
![image showing the result of the example code](images/example_tab.png)

### Events
```applescript
on advancement progression update:
    broadcast "Advancement Progression Update Event Triggered"
    broadcast "player: %player%"
    broadcast "advancement-id: %event-advancement-id%"
    broadcast "progression: %event-progression%"
    broadcast "past-progression: %event-past-progression%"

on advancement player data load:
    if event-loaded-successfully is true:
        broadcast "Advancement Player Data Load Event Triggered"
        broadcast "player: %player%"
        broadcast "loaded-successfully: %event-loaded-successfully%"
    else:
        broadcast "Advancement Player Data Load Event Triggered"
        broadcast "player: %player%"
        broadcast "loaded-successfully: %event-loaded-successfully%"
        broadcast "error: %event-error%"
```

## License

[Unlicense](LICENSE) (public domain).
