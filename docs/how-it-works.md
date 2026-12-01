# How it works

Every player who opted in has an illness level. You never see it as a number, on purpose. You notice it by what goes wrong.

## It grows when you're alone

Playing alone, it slowly gets worse. Being near a friend (16 blocks or so) slows it down and can push it back a bit. Pets help too, less than a person but they count.

| Makes it worse | Helps |
|---|---|
| Darkness | A friend within 16 blocks or so |
| Big drops right next to you | Pets |
| Deep caves with nobody around | A lit room with a roof |
| The Nether | |
| Hunger | |
| Getting hurt | |
| A friend leaving after you spent time together | |
| Dusk, outdoors or in a dark room | |

![The way home, at night](img/way-home.webp)

*A tower and floating houses at night.*

Dying is hard on you, and a monster's kill is worse than a fall or lava. Seeing a friend or your own pet hurt by a monster hurts too. So does a friend dying, though that eases when the monster dies, more if you killed it.

Low health, thunder, fighting a lot and shadows pushing or standing close add up as well.

??? warning "Spoiler: what counts as what"
    | Thing | Rule |
    |---|---|
    | Darkness | Light level 2 or less, only in the overworld. A torch, lantern or redstone torch in either hand, or Night Vision, stops it |
    | Pit | A drop of 5 blocks or more |
    | Deep caves alone | Below y 0 with nobody within 16 blocks |
    | Hunger | 5 food or less (2.5 drumsticks), starving at 0 is worse |
    | Low health | 3 hearts or less |
    | Dusk | Sunset to midnight. Safe only in a lit room (light 12 or more) with a roof |

    Anyone within 16 blocks in the same dimension counts as a friend, opted in or not. At the worst point only people you recognise count. The first friend counts 1, each extra one 0.2 more, up to 1.7, all times (1 - 0.3 x illness). Someone who vanished for you doesn't count. Stress and calm are not saved and start at 0 when you join.

    A friend or pet hurt by a monster in your sight (within 24 blocks) costs 0.05 per heart, up to 0.25 a hit. A friend dying costs 0.5. The easing after the monster dies lasts 1 minute.

    Two deaths within 2 minutes don't stack. Fighting only counts a little, and it has a cap. Something rattling a chest in your house also stresses you.

![The worse it gets, the less home looks like home.](img/home-lean.webp)

*The worse it gets, the less home looks like home.*

## It never really goes away

Support stabilises you, it doesn't cure you. The worst point you reach leaves a mark, and help only brings you partway back down from it.

??? warning "Spoiler: the numbers"
    | Fact | Number |
    |---|---|
    | Alone, nothing to full | About half an hour |
    | Lowest help can take you | 60% of the highest level you ever reached |
    | Creep with friends around | A quarter of normal speed |
    | Climb when stressed | Up to five times faster, even with friends |

    Creative and spectator pause it.

## What it does, roughly in order

| Stage | What you notice |
|---|---|
| Early | Words in books are spelled wrong, some item names are gone, you hear a door you closed earlier |
| Then | The paintings on your walls aren't the ones you hung. Friends' names look misspelled in chat. Figures stand at the edge of the screen |
| Later | Numbers stop making sense, coordinates swap, your own house looks slightly different, a shadow watches you through the window at dusk |
| Worst point | You stop recognising your friends. They look like shadows, eight of them around you, all moving the same way |

Then one night you fall asleep in your bed and wake up somewhere that is almost home. That's [the Tangle](tangle/index.md).

## Only you see it

Everything happens on your screen only. Your friends see the normal world. To them you're running from nothing, hitting the air, calling them by the wrong name.

!!! tip "Let them know"
    Use `/mindworks share true` and your friends get small hints when you don't recognise them.
