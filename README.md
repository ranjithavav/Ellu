# Ellu

Ellu is an animated baby elephant you can play with in the browser, in the spirit of Talking Tom.
Ellu does not talk and needs no microphone: touch it and it answers with elephant sounds,
faces and movements.

There are two versions:

- **2D** – `index.html`, a drawn (SVG) Ellu.
- **3D** – `3d/index.html`, a rigged 3D model shown with three.js.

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

Emotions: happy, laughing, sleepy, crying, angry, hungry. It works on phones and desktops.

## Run it locally

The pages are plain static files; any static web server works. From the project folder:

```powershell
python -m http.server 8765 --directory docs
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
  CC0 1.0. The other sounds are made in the browser. See `sounds/CREDITS.md`.
- 3D rendering: [three.js](https://threejs.org/).
- Reference picture: FLUX.1-schnell; 3D model: TRELLIS (both run on Hugging Face Spaces).
- Font: Baloo 2 (Google Fonts).

Developed by Ranjith A V.
