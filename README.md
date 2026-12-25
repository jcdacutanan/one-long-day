# One long day

A living valley from sunrise to starlight, drawn in your browser as you watch. Scroll, and the sun moves. Reach in, and things move back.

**[Open the site](https://jcdacutanan.github.io/one-long-day/)**

![A purple mountain valley at sunrise, with a flock of birds spelling good morning](og.jpg)

## What's in the day

| Time | What you can do |
| --- | --- |
| Dawn | Type a word and a flock of birds spells it |
| Noon | Pull sheets off a washing line, change the weather, reshape the valley |
| Storm | Tap or drag to conduct lightning, then let it pass |
| Dusk | Write a tune with birds on five wires |
| Night | Light fireworks over the lake |
| Lake | Dive under, among jellyfish, fish and a whale |
| Aurora | Paint the northern lights with your hand |

The season button changes every scene above the water. **Watch the film** plays the whole day by itself. **Photo** makes a postcard.

## Send it to someone

Add a name and a season to the address, and the flock spells that name:

```
https://jcdacutanan.github.io/one-long-day/?for=Maria&season=winter
```

Names can be up to 14 characters. Seasons are `spring`, `summer`, `autumn` and `winter`.

## How it's made

Everything is in `index.html`: a WebGL shader for the landscape, canvas for the living things, and Web Audio for the sound. There are no code libraries, images or recordings in the scene, and no build step. The two typefaces come from Google Fonts. `sw.js` keeps a copy for offline visits.

To run it locally:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

Animation is reduced for visitors who ask their device for less motion.

Made with Claude.
