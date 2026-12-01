# Getting started

## What you need

Two mods. Core is the shared base, Dementia is the illness itself.

| Mod | Download |
|---|---|
| Mindworks Core | [CurseForge](https://www.curseforge.com/projects/1753301) |
| Mindworks: Dementia | [CurseForge](https://www.curseforge.com/projects/1753308) |

| Minecraft | Loaders | Minimum loader |
|---|---|---|
| 1.21.1 | Fabric | 0.16.0, plus Fabric API |
| 1.21.1 | NeoForge | 21.1.248 |
| 1.20.1 | Fabric | 0.16.0, plus Fabric API |
| 1.20.1 | Forge | 47 |
| 1.20.1 | NeoForge | - |

Forge and NeoForge need nothing else.

Since 2026.11.0901 the loader and the Minecraft version are in the jar file name, like `mindworks-dementia-fabric-1.21.1-<version>.jar`.

[Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat) (2.6.0 or newer) is optional. If it's installed the mod uses it too. Friends you don't recognise sound wrong, and in the Tangle old phrases come back behind you.

## Single player or server

Both work. In multiplayer the server and every player need the mods. Realms doesn't support mods, so it won't work there.

## First launch

The first time you try to enter a world with the mod, you get a screen titled "Before you play Mindworks".

![The "Before you play Mindworks" screen. Read to the end and "I understand" unlocks.](img/screen-disclaimer.webp)

*The "Before you play Mindworks" screen. Read to the end and "I understand" unlocks.*

It shows up in these places:

| Where | Also from quick play |
|---|---|
| Before "Create New World" | - |
| Before opening a saved world | Yes |
| Before joining a server (list or direct connect) | Yes |

It has the sections "About Mindworks", "If this feels familiar" and one for dementia, "Who are you? - dementia". Scroll to the end ("Read to the end") and "I understand" unlocks after a short countdown.

| Button | What it does |
|---|---|
| Find a helpline | Opens findahelpline.com |
| Back (or ++escape++) | Takes you out without entering |

Each section is saved separately, and the effects stay blocked until you accept. If you install another module later, its section is added and the screen comes back.

??? warning "Spoiler: the countdown"
    "I understand" unlocks 5 seconds after you reach the end of the text. It reads "I understand (5)" and counts down.

### Mindworks experiences

Once the world is on screen, a second screen opens by itself: "Mindworks experiences". It has one row per illness the world offers, with nothing preselected. "Done" stays locked until you answer every row.

![The "Mindworks experiences" screen. Pick Experience it or Support others.](img/screen-consent.webp)

*The "Mindworks experiences" screen. Pick Experience it or Support others.*

The text says nothing starts unless you choose it. If you close it without pressing "Done" you stay a supporter, and it asks again next time you join. If the world offers nothing, or you play on vanilla, you're never asked.

Later you can open it again from the **Mindworks** button in the pause menu, and it shows your current choice. Each row has two options.

| Choice | What happens |
|---|---|
| Experience it | You get the illness. It starts mild and grows slowly while you play. |
| Support others | You see the world as it is, and your presence helps friends who chose to experience it. |

You can change this any time from the pause menu button, or with `/mindworks consent mindworks_dementia:dementia false`.

## Screen effects

Some effects can be uncomfortable (blur, double vision, flashes, falling). In the Mindworks screen there's a **Screen effects** menu where you can turn any of them off. The game still works without them.

### How to turn one off

1. Press ++esc++. In the pause menu, click **Mindworks** in the top left corner.

![The pause menu. The Mindworks button is in the top left corner.](img/screen-pause.webp)

*The pause menu. The Mindworks button is in the top left corner.*

2. In "Mindworks experiences", click **Screen effects...** in the top right corner.

![The Mindworks experiences screen. Screen effects... is in the top right corner.](img/screen-consent.webp)

*The Mindworks experiences screen. Screen effects... is in the top right corner.*

3. Click an effect until it says **OFF**. Then click **Done**.

![Screen effects. Here Double vision is off.](img/screen-effects.webp)

*Screen effects. Here Double vision is off.*

The change is saved on your computer and works in every world.

## Compatibility

| Mod | Works | Notes |
|---|---|---|
| Fabric API | Required on Fabric | Forge and NeoForge builds don't need anything extra |
| Simple Voice Chat | Optional | Only used if it's installed |
| Sodium, Embeddium | Yes | Small patches hide copies of houses in the Tangle properly, and only apply when those mods are there |
| Iris and shaders | Yes | The effects go through the normal game pipeline. That's the extent of what's tested |
| SkinsRestorer, offline-mode skins | Yes | Shadows copy whatever skin the tab list shows |

Content from other mods fits in on its own. Modded paintings, biomes and trees, wood types for shadow houses, music discs and tameable pets all count.
