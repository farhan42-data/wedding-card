# Walima Invitation — Muhammad Farhan Lodhi & Areej Naveed

A single-page animated Walima e-invitation.
Saturday, 2 January 2027 · 1:00 PM · Koh-e-Noor Hall, PC Hotel.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole invitation. All four images are embedded, so this file works on its own. |
| `music.mp3` | Optional. Drop your track in beside `index.html` and it plays on the opening tap. |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is. |
| `CNAME` | Added when the custom domain is connected. |

## Adding music

Name your audio file `music.mp3` and put it in this folder. Nothing else to change.
If the file is missing or will not play, the page falls back to a built-in ambient
score, so the invitation is never silent.

To change the filename, volume or fade, edit these near the top of the script in
`index.html`:

```js
var MUSIC_URL    = "music.mp3";
var MUSIC_VOLUME = 0.55;
var MUSIC_FADEIN = 3.5;
```

Music only ever starts after the guest taps the wax seal — never on page load.

## Notes

- Mobile first; tested on narrow phones, tablets and desktop.
- Honours `prefers-reduced-motion`: the opening becomes a short crossfade.
- The Qur'anic verse is Surah Ar-Rum 30:21.
