# Playing with friends

The mod is built for friends. One of you can experience it while the others support, or several of you can have it at once.

![Two figures standing in the grey grass](img/shadow-far.webp)
*Sometimes the people around you look like this.*

## Supporting

If you pick "Support others", nothing strange ever happens to you. You see the world as it is. Your presence still counts: when you're near a friend who has it, it grows slower for them and backs off a bit.

![Is that really them?](img/friend-copy.webp)

*Is that really them?*

## Help that works

| Do | Why |
|---|---|
| Stay close, about 16 blocks | The biggest help there is |
| Light their house, sleep at night, keep them fed | Basic care |
| Drop them something you renamed at an anvil | It becomes a keepsake that calms them when they hold it, and they never forget its name |
| Help them tame a pet | Pets help, and in the Tangle a pet can guide them home |

!!! warning
    Don't leave suddenly after spending time together. It hurts them for a while.

## When they don't recognise you

At the worst point you look like a shadow to them, with seven copies of you standing in a ring. They have to look right at your face for a few seconds to recognise you. Stand still in front of them and let them.

If they turn sharing on (`/mindworks share true`, or the "Let friends know" toggle in the Mindworks screen), you get hints.

| When | Message |
|---|---|
| Action bar | "*name* does not recognise you right now" |
| Action bar, later | "*name* recognises you again" |
| You look at them | "*name* probably can't recognize you" |

You never get distorted as a supporter, and you always count as help. Two players who both opted in and stand near each other help each other too. At the worst point only friends the other player has recognised count.

Creative and spectator mode pause the illness for whoever is in them.

## The Mindworks screen

The pause menu button opens "Mindworks experiences". There you pick "Experience it" or "Support others", and the "Let friends know" toggle sits below.

The toggle is off by default. When it's on, other players may be told how you're doing, like when you don't recognise them or you're lost at night. When it's off, nothing about your experience is shown to anyone. Press "Done" to keep your choice or "Cancel" to leave it.

## Voice chat

With Simple Voice Chat, a friend who doesn't recognise you hears you broken and coming from the wrong place. When they know you again you sound normal.

## When they're lost

If they fall asleep and wake up in the Tangle, you can go in after them. See [Lost friends](tangle/multiplayer.md).

??? warning "Spoiler: when you disappear for them"
    You will vanish for them for a whole afternoon, and it's not a one-off. The first time comes after about an hour of play, and the first Tangle visit counts as one too. After that it can happen again after roughly six more hours of play without a Tangle visit. If they leave the Tangle without finding home, the next one comes sooner. The server can change this with `vanish_frequency`.

    It only begins in the afternoon (ticks 6000 to 8000, noon to about 2 pm), in the overworld, when another player is within 48 blocks and you're awake. After the gap is up it waits for that window. It hits every other player on the server, those who join later too, and it survives reconnects and restarts.

    Only one player at a time loses their friends, and the next one starts 30 to 60 minutes after the last. If they leave the Tangle without finding home, the next one comes after 20 minutes of play, each further miss shortens it to three quarters, never under 10 minutes. Finding home clears that.

    It starts with a shock: their illness jumps by the equivalent of 2 minutes at once, and it keeps rising while they're gone if no friend is near. It ends when they've slept for at least 2.5 seconds, when they turn the illness off, or by itself after 25 minutes online. You only come back when they aren't looking your way (outside 75 degrees, behind a wall or over 32 blocks), within 30 seconds at most. If they play alone, the same hour rule takes them in on the first night they sleep after it, but only above 60%.

    They can't see you, hear you or read your chat, but you can see them. If they shared their state you get told: "*name* does not recognise you anymore. To them you are not here. Stay near them. It passes once they sleep." When it's over: "*name* knows you again."

    While you're gone for them, the two of you can't hurt each other, your sounds and particles don't reach them, you're out of their tab list, and you don't count as company or support. Your blocks within 64 blocks fade in late. Items you drop come in from anywhere after 3 to 7 seconds each.

    A sign you place stays unseen for 30 to 60 seconds and a shadow writes the same words on another sign nearby. Words you add to an existing sign show up 30 to 60 seconds late. Your earlier chat lines vanish from their chat as if never written, and they come back with you. Your name is blank wherever they would read it, and a message that was only your name goes out as "...". No music plays for them until you're back.

    The people near them are told in chat when it starts, and if you share, "*name* probably can't recognize you" shows on the action bar when they look at you within 32 blocks.

    Stay near them. Your blocks show up for them late, your signs get rewritten by a shadow. That night they'll go into the Tangle, so be ready to follow.
