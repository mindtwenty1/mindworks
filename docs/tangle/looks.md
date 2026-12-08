# How it looks

!!! warning "This page is a spoiler"
    It lists what the Tangle does to your screen and your ears. If you'd like to be surprised, skip it.

![Far copies come apart into missing textures and flat colour.](../img/tangle-missing-textures.webp)

*Far copies come apart into missing textures and flat colour.*

The Tangle gets worse the longer you stay. It reaches full strength after about 15 minutes. The flesh sky and the breathing fog are there from the first second and only grow stronger.

![A grey street under a sky of threads](../img/tangle-grey-street.webp)
*Flat and grey, with threads overhead.*

## What you see

| Effect | What it looks like |
|---|---|
| Flesh sky | Veins and flesh instead of a sky |
| Breathing fog | The fog closes in, then draws back. The sky stays clear |
| Neurons | In the sky, dying off one by one |
| Threads | Hang between the houses. Walk through one and you get a warm, washed out flash of a memory. Some are snapped and dangle |
| Outline figures | People that are only pale outlines, with the world showing through. They always face you and fade when you come close |
| Plaques | A grey crust that grows over the houses |
| Grey | For 8 to 20 seconds the whole world goes flat and grey |
| Missing textures | Blocks of far houses turn magenta and black, or one flat colour. Walk up and they come right |
| Holes | Black patches in the walls and floors of the houses |
| Stretched houses | Doors twice as tall, windows sunk, stairs and fences slid away |
| Photos | Your own photos hang on the walls. Every person in them has no face |
| Skull dome | A dome closing over everything |
| Frozen moments | The view freezes for a moment in a grainy, washed frame |
| Lagging edges | A second view trails behind at the edges |
| Turn blur | Turning your head smears the view |
| Blackouts | The screen goes black. When it clears you face another way |
| Compass | Points steadily at nothing, then at something else |
| Animals | Washed out of colour |
| Inventory | Open it and your figure always looks away from the mouse |

Some of this you can soften in the Screen effects menu. See [Commands and config](../config.md). Missing textures are not in that menu.

![An echo of you, blurred, under upside down houses](../img/tangle-echo.webp)
*An echo of you.*

??? warning "Spoiler: the order they arrive in"
    Each effect starts at a look level. It rises with every minute and with how bad your illness is.

    | Level | What starts |
    |---|---|
    | 0 | Flesh sky, breathing fog |
    | 0.10 | Neurons |
    | 0.15 | Threads |
    | 0.20 | Outline figures |
    | 0.25 | Plaques |
    | 0.30 | Flat grey |
    | 0.35 | Missing textures |
    | 0.40 | Holes |
    | 0.45 | Stretched houses |
    | 0.50 | Photos |
    | 0.55 | Skull dome |
    | 0.65 | Frozen moments |
    | 0.70 | Lagging edges |

    Level = 0.05 + 0.15 x illness + minutes / 15 x (0.4 + 0.5 x illness). Illness is 0 to 1.

??? warning "Spoiler: missing textures"
    | Thing | Value |
    |---|---|
    | Which blocks | Solid blocks of far houses, drawn as slightly larger cubes over the real block |
    | Look | Magenta and black, or one flat map colour with shading. Half and half by block position |
    | Within 20 blocks of a house | None |
    | 20 to 70 blocks | Rises from 0 to 60% of its blocks. Stays at 60% beyond |
    | More than 160 blocks from your real house | At least 15% stay broken, even up close |
    | Walking up | 12 blocks are fixed every 10 ticks |
    | Range | 96 blocks |
    | Clarity | Scales it to zero |

    It's client only.

??? warning "Spoiler: the other looks"
    | Effect | Numbers |
    |---|---|
    | Threads | The flash lasts 8 ticks, at most once every 10 seconds. A third are snapped. Two twisted strands link up to 56 blocks |
    | Outline figures | 28 to 56 blocks away in the streets. One within 16 blocks fades and stands again elsewhere |
    | Plaques | Spread over houses within 40 blocks, 1 block per 2 seconds per house. They start at windows, doors, beds and lamps. A house you saw earlier is more covered. Only on your screen |
    | Neurons | Nerve cells joined by threads with sparks. They die one at a time, up to 80% after 20 minutes, and stay dead |
    | Flat grey | Every 45 to 150 seconds, held 8 to 20 seconds, fades over 40 ticks |
    | Holes | Up to 3 per house within 48 blocks. Nothing falls in |
    | Stretched houses | Done once when you first come within 48 blocks. All doors twice as tall, 60% of windows sunk 2 blocks, 70% of stairs, slabs, fences, crafting tables, lecterns and flower pots slid 2 to 3 blocks |
    | Photos | One per house, up to 6 within 40 blocks, 1.4 blocks wide. Photos you hold in your hand are faceless too |
    | Frozen moments | Every 40 to 120 seconds, for 10 ticks |
    | Lagging edges | The second view is 1 second behind |
    | Turn blur | Peaks at 320 degrees per second, fades slowly, and focus returns once you stop |
    | Breathing fog | In to 24 blocks and out to 64, every 12 seconds |
    | Blackouts | Every 60 to 180 seconds, not with a screen open. Black for 2 seconds. Halfway through you are turned 90 to 270 degrees, your pitch and hotbar slot change and the time of day jumps |
    | Crowd | The first visit in a world has 14 outline figures. Each later visit has 2 fewer, down to 1. Inside a visit one leaves every 3 minutes, down to half. Visits are counted in `mindworks/tangle_visits/` |

![Sometimes the blocks lose their textures and everything goes flat grey.](../img/tangle-flat-grey.webp)

*Sometimes the blocks lose their textures and everything goes flat grey.*

## What you hear

Old Minecraft songs come back in pieces. One fades in broken, almost clears, then falls apart and is gone. The longer you're lost, the shorter and fainter they get. Now and then a few eerie seconds of a disc sound in your head, an incomplete memory.

Between them you get a low drone, knocks and creaks from the doors and chests of the copies, footsteps coming up behind you, a whisper behind your head and a far wail. Sounds come from the wrong side.

Near the real house the drone calms down. That's one more way to tell you're close.

??? warning "Spoiler: the ambience"
    Every 8 to 25 seconds something happens around you, often right after the drone drops away for a few seconds. Knocks and creaks come from doors and chests 8 to 24 blocks away. Stay near one house long enough and its chests and doors start to rattle by themselves, with no figure. Any sound may be mirrored through you at the same distance, so steps on your left are heard on your right. When the Forgetting notices a friend, a swell rises and cuts to silence.

## Voice chat

With Simple Voice Chat, a phrase someone said earlier plays behind you every 40 to 90 seconds, turned into a whisper. Strangers' voices come out crushed and from 4 to 10 blocks away from where they really are.

A friend standing near the Clarity Fire hears a phrase come out of the flames now and then, repeated four times, fading each time.

??? warning "Spoiler: the numbers"
    | Thing | Value |
    |---|---|
    | Phrase length | 0.6 to 3 seconds, at most 8 kept per player |
    | Voice | A whisper in the speaker's own colour of voice |
    | Reversed | 30% come out backwards, or word by word backwards |
    | Position | Just behind your head |
    | Fire | Speaks to friends within 10 blocks every 12 to 25 seconds, at volume 1, 0.55, 0.3 and 0.15 |
    | Unknown voice | Crushed to 24 levels, drops 16% of the frames, jumps to a new spot 4 to 10 blocks away every 3 seconds |

## The camera

It shows NO SIGNAL, hisses like a TV with no signal and takes nothing.
