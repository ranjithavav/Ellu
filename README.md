# Ellu
<img width="997" height="747" alt="image" src="https://github.com/user-attachments/assets/43949610-512d-443d-84d7-1864f52fd85b" />

Ellu is an animated baby elephant you can play with in the browser, in the spirit of Talking Tom.
Ellu does not talk and needs no microphone: touch it and it answers with elephant sounds,
faces and movements.

There are two versions:

- **2D** – `index.html`, a drawn (SVG) Ellu.
 https://ranjithavav.github.io/Ellu/
- **3D** – `3d/index.html`, a rigged 3D model shown with three.js.
 https://ranjithavav.github.io/Ellu/3d/

## What Ellu does

| Touch / event | Reaction |
| --- | --- |
| Head, ears, trunk, belly, feet, tail | A different sound and action for each part |
| Hold the trunk | Sprays water |
| Rain (comes at random times) | Holds up an umbrella with the trunk |
| Breeze (random) | Ears flap, eyes squint |
| Ants run across the screen (random) | Ellu turns and watches them |
| A honeybee buzzes in (random) | It circles Ellu's head and flies off; Ellu follows it with head and eyes, then giggles |
| Hungry after a while | Shows a banana bubble; tap it to feed Ellu |
| Left alone | Gets drowsy and falls asleep (Z Z Z); tap to wake |
| Too much poking | Gets angry or cries |
| Light bulb (top right) | Turns the light on and off |
| Clouds (3D page) | Drift across the top, faster in the breeze, grey in the rain |
| Page minimized, hidden or not the active window (3D page) | Everything pauses, sound too, and carries on when you come back |

Emotions: happy, laughing, sleepy, crying, angry, hungry. It works on phones and desktops.

The 3D Ellu also has these, each with its own face, movement and sound:

| Emotion | What it looks like | When it happens |
| --- | --- | --- |
| Sarcasm | One raised eyebrow, half-closed eyes, a crooked smile | Tap the head, an ear or the belly 3 times in a row |
| Determination | Lowered brows, focused eyes, firm mouth | Tap the trunk 3 times in a row |
| Panic | Shaking, sweating, wide eyes darting about | Flick the light 4 times quickly; sometimes when the bee circles |
| Pride | Head held high, closed-mouth smile, sparkles | After spraying water |
| Disgust | Wrinkled nose, turns away | Tap the mouth |
| Nostalgia | Gentle smile, dreamy eyes looking up, hearts | After the rain ends |
| Curiosity | Leans forward, big eyes, a question mark | When ants appear |
| Guilt | Looks down with worried brows | A moment after getting angry |

Sarcasm, pride, nostalgia and curiosity also come by themselves now and then when nobody touches Ellu.

The 3D Ellu has about 70 sounds. Most feelings have two or three versions and the page never plays the
same version twice in a row. There are also small ones in between: a sigh when getting drowsy, a gasp when
rain starts or the light goes out, whimpers when hungry, hiccups after crying, a purr when petted while
happy, "yum" after a banana, and soft coos when left alone.

## Run it locally

The pages are plain static files; any static web server works. From the project folder:

```powershell
python -m http.server 8765 --directory .
```

Then open <http://localhost:8765/> (2D) or <http://localhost:8765/3d/> (3D).
Opening the HTML file directly from disk does not work for the 3D page, because the browser
blocks loading the model from `file://`.

## Put it on GitHub Pages

Everything the site needs is in `docs/`, so GitHub Pages can serve it as it is:

1. Push this project to a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, pick **Deploy from a branch**, branch `main`, folder `/docs`.
4. After a minute the site is at `https://<your-username>.github.io/<repository>/`,
   and the 3D Ellu at `.../3d/`.



## Credits

- Elephant trumpet sound: "Elephant voice - trumpeting" by Info-farmer, Wikimedia Commons,
  CC0 1.0. The other sounds are made in the browser. See `docs/sounds/CREDITS.md`.
- 3D rendering: [three.js](https://threejs.org/).
- 3D model: made with Meshy (image to 3D) from a licensed picture. The earlier model: FLUX.1-schnell
  and TRELLIS on Hugging Face Spaces.
- Font: Baloo 2 (Google Fonts).

Developed by Ranjith A V.
