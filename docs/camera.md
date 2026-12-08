# Camera and photos

You have a camera from the start. It doesn't take an item slot.

![A wall of paintings that changed their motif](img/paintings.webp)
*Paintings change too once you start to forget.*

## Keys

| Key | What it does |
|---|---|
| ++v++ | Raise the camera, press again to put it away |
| Attack (left click) | Take a photo |
| Scroll | Zoom, up to x4 |
| ++g++ | Open your photos |
| ++o++ | Mindworks settings |
| Hold ++left-alt++ | Free the cursor |

You can change all of them in Controls, under Mindworks. Five seconds after you enter a world, a toast in the top right tells you how to open the camera, until you have done it once. The first time you raise the camera a toast says "Your camera: Press V to open it". With the camera up, a hint bar shows the keys: shoot, scroll to zoom, selfie, cursor and put away.

The selfie view is the normal perspective key from vanilla (F5 unless you changed it). Mindworks has no key of its own for it.

Hold ++left-alt++ and the cursor comes free, with two buttons: "Settings" at the top left and "Photos" at the top right. Let go and it closes. ++o++ opens the Mindworks screen. If the server offers nothing to set, you get "This server has nothing to set for Mindworks".

## Photos

Press ++g++ to see what you took. The window is called "Photos". With none yet it says "No photos yet. Raise the camera and click to take one." Browse with the left and right arrow keys.

??? warning "Spoiler: the gallery"
    Photos sit in a 4 by 3 grid per page, newest first. Click one to open it large. The arrow buttons and the left and right keys go to the next photo or turn the page. Thumbnails are drawn as remembered once per opening. A photo reopened within 5 seconds looks the same. At high illness an open photo is redrawn every few seconds.

Every photo has two versions.

| Version | What you see |
|---|---|
| As taken | The scene the way it really was |
| Remembered | The way you remember it now. It's drawn again every time you look, so it changes |

When it's mild, small things go. A block is missing, there's grass from another biome, your house stands in another wood, the bed is another colour, the door sits one block over.

Later windows are walled up. People look away or at the sky and their faces wash out. Near the end someone in the photo wears a stranger's skin, a figure appears that wasn't there, and your house in it looks abandoned.

Photos show their picture when you hold them in first person like a map, in the tooltip, in item frames and in inventory slots. Each player sees the picture through their own state, as grey and faded as their own screen. A friend you give it to sees it true.

A printed photo is redrawn "as remembered" for whoever looks. At high illness it changes suddenly while it's open. Photos don't stack.

Your pets always stay sharp. Named pets keep their name tag in the picture. A pet only counts as part of the shot if it's near the middle of the frame.

Photos are saved per world in `mindworks/photos/` in your game folder. The saved PNG always shows the real scene. "Remembered" only exists on your screen.

??? warning "Spoiler: limits"
    | Limit | Value |
    |---|---|
    | Zoom | Up to x4, 15% per scroll notch, label like "x1.5" |
    | Photo size | 640 by 480 |
    | Print size | The PNG has to fit in 48 KB, or "This photo is too big to print" |
    | "A Picture to Keep" | Pet within 64 blocks counts as near |

??? warning "Spoiler"
    From the middle on, the people and animals in your remembered photos turn to look at the camera.

    Near the end your house in the remembered version decays: holes in the walls, cobwebs, moss, broken panes, doors ajar, furniture gone and everything darker. Paintings inside the photos change too.

## Printing

In the gallery you get three more buttons.

| Button | Result |
|---|---|
| "Delete" | Removes the photo and its scene |
| "As taken" / "Remembered" | Toggles the version |
| "Print" | Costs one paper, gives an item called "Photo" |

No paper gives "You need paper to print it". A huge photo gives "This photo is too big to print". A good print says "Printed". A printed camera photo stays called "Photo". It calms you when one of your own pets is in the shot, named or not.

The quick way: sneak and use a paper on your own named pet (within 8 blocks). That one becomes "Photo of *name*", with the note "Holding it calms you, even when they are far away." Taking its photo with the camera also gives "You took a photo of *name*".

## Songs tab

Next to Photos there's a Songs tab. Rename a music disc at an anvil to the name of its song and it goes there, so you can play it whole any time. See [Songs](songs.md).

## In the Tangle

The camera shows NO SIGNAL there, hisses like a TV with no signal and takes nothing.
