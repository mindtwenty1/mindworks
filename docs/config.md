# Commands and config

## Commands for everyone

| Command | What it does |
|---|---|
| `/mindworks consent mindworks_dementia:dementia true` | Opt in. Nobody can opt in someone else |
| `/mindworks consent mindworks_dementia:dementia false` | Opt out. Clears everything |
| `/mindworks share true` | Friends get small hints about your state (off by default) |
| `/mindworks status` | Shows what you opted into |

For operators (permission level 2 and up, or a single player with cheats) it also prints `severity`, `peak` and `floor` for each illness, plus `distress`, `calm` and the pet anchors.

Replies say things like "You opted in to *name*. You can opt out any time.", "You opted out of *name*.", "Friends may now be told how you are doing." and "Nothing about your experience will be shown to other players." Supporters see "You are a supporter: you see the world as it is, and your presence helps others." A wrong name gives "Unknown experience", and an illness the server turned off gives "*name* is not offered on this server."

The "Mindworks" button in the pause menu does the same with buttons.

## Server config

The file is `config/mindworks/server.properties`. It's created on the first start and missing keys are added.

| Key | Default | Meaning |
|---|---|---|
| `illnesses` | `*` | Which illnesses players can opt into. `*` is all, empty means everyone can only support |
| `chat_echoes` | `true` | Chat lines get misremembered in the Tangle |
| `shadow_frequency` | `1.0` | How often shadows show up. `0` turns them off, `0.5` is half |
| `shadow_max` | `3` | Most shadows at once |
| `night_frequency` | `1.0` | How often a bad night takes someone into the Tangle. `0` turns it off. Higher also shortens the cooldown between nights |
| `vanish_frequency` | `1.0` | How often friends disappear for someone. `0` turns it off |

The file is read once when the server starts. Edit it, then restart the server. In single player, reopen the world. Chat echo and shadow settings are sent to each player when they join. The old key `tangle_frequency` is moved into `night_frequency` and `vanish_frequency` and removed. `shadow_max` is also capped by illness level. Negative numbers become 0 and bad numbers fall back to the default with a warning in the log. If an illness is turned off, players keep their choice and it comes back when it's turned on again.

## Client

Under the Mindworks button there's "Screen effects" ("Turn off any effect that makes you uncomfortable"). Five work in the overworld.

| Effect | What it does |
|---|---|
| Edge blur | The edges of the screen blur as it gets worse |
| Double vision | At the worst point, a slow second image drifts over the view |
| Heart pulse | Under stress the edges darken with your heartbeat, with a jolt on a fright |
| Phantom fall | At a drop, the view falls over the edge |
| Lost time | The sun races and everything around hurries (it's timed, you don't have to stand still) |

![Lagging edges in the Tangle](img/tangle-echo.webp)
*Lagging edges in the Tangle.*

Seven are only for [the Tangle](tangle/index.md).

| Effect | What it does |
|---|---|
| Turn blur | Turning your head smears the view |
| Lagging edges | A second view lags behind at the edges |
| Frozen moments | The view freezes for half a second now and then |
| Racing time | Days race, run backwards or cut between noon and midnight |
| Flashes | Touching a thread gives a bright flash |
| Beating sky | The veins in the sky beat with your heart |
| Breathing fog | The fog closes in and draws back |

## Keys

All are in Controls under "Mindworks".

| Action | Key |
|---|---|
| Camera | ++v++ |
| "Camera: photos" | ++g++ |
| "Camera: Mindworks settings" | ++o++ |
| "Camera: free the cursor" | Hold ++left-alt++ |

## Client files

Your choices live in `config/mindworks/`: `disclaimer.properties`, `effects.properties`, `tutorial-camera.done` and a `friends/` folder with the skins shadows borrow. Delete `tutorial-camera.done` to see the camera tip again. Delete `disclaimer.properties` to see the disclaimer again. The consent screen isn't a file, the server remembers your choice.

Photos, item memory, echoes and your home bed live per world in `mindworks/` in your game folder, under `sp_` plus the save name or `mp_` plus the server address. Deleting a file there resets that memory. `tangle_visits/` counts your Tangle visits. Item memory, echoes and home only record while you have the illness.

The mod's own action bar lines stay on screen longer than vanilla's.

## Languages

English, Russian and Spanish (Spain and Latin America) are official. There are drafts for German, French, Italian, Portuguese (Brazil), Dutch, Polish, Ukrainian, Turkish, Arabic, Hindi, Indonesian, Vietnamese, Japanese, Korean and Chinese. If you want to help translate, ask on [Discord](https://discord.gg/rtnxz2KpF6).
