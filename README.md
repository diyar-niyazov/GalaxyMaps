# GalaxyMaps

Directions across the universe, on a map you already know how to use.

**[galaxies.wiki](https://galaxies.wiki)** · [Demo video](https://www.youtube.com/watch?v=vTDPDL1xQxg)

[![GalaxyMaps, locked on Earth](docs/screenshots/01-homepage-hero.png)](https://www.youtube.com/watch?v=vTDPDL1xQxg)

"Polaris is 433 light-years away" is a fact nobody can really feel. But everyone knows how to use a map: search for a place, hit Directions, see how long it takes. GalaxyMaps gives the universe that same interface. It's one continuous 3D map that runs from Earth out past the Milky Way to the edge of the observable universe, and the positions and distances come from real catalogs, not a pretty skybox.

We built it at BigRed//Hacks 2026, where the theme was Navigation.

## What you can do

- Search 919 objects (planets, moons, spacecraft, stars, black holes, nebulae, galaxies) plus about 109,000 background stars. Search forgives typos, so "betelgeuze" works, and catalog IDs like "M31" work too.
- Click anything to get a card with a photo, a few sourced facts and its distance from Earth.
- Ask for directions. Earth to Mars gives you an idealized Hohmann transfer: about 8.5 months, plus the next launch window. Anything farther away is a straight line at light speed or at Voyager 1's speed. Earth to Polaris takes 433 years for light and 7.7 million years for Voyager.
- Press Play and watch the planets move.
- Compare sizes, take a guided tour, see where something sits in Earth's sky, or share a link to the exact view you're looking at.
- Talk to it. With an xAI key, you can say "take me to Saturn" and Grok will drive the app. It can only act through the same tools the UI uses, so the numbers always come from the app, never from the model.
- Put on a headset. Enter VR opens the same map in WebXR; you look at something and pinch to fly there.

<p>
  <img src="docs/screenshots/02-saturn-detail.png" width="49%" alt="Saturn's destination card">
  <img src="docs/screenshots/mission-control.png" width="49%" alt="Asking Grok about the Andromeda Galaxy in Mission Control">
</p>

## Running it locally

You need Node 22 or newer.

```
npm install
npm run dev
```

That opens the app at http://localhost:5173 (the API runs on :8787). The dataset lives in `public/data/` and is committed, so everything except Grok works offline with no keys.

For the Grok features (voice, chat, read-aloud, image generation), add an xAI key:

```
cp .env.example .env    # then set XAI_API_KEY
```

The key never leaves the server. Without one, Mission Control falls back to a scripted guide.

Other useful commands:

- `npm test` runs the unit tests
- `npm run build && npm start` serves a production build on :8787
- `npm run data` re-downloads every source and rebuilds the dataset (see [docs/DATA.md](docs/DATA.md))

Deploying to Vercel or Heroku is covered in [docs/DEPLOY.md](docs/DEPLOY.md).

## How it works

Every position is stored in Sun-centered coordinates, in kilometres, as a 64-bit float, and re-centered on the camera each frame. That's what lets one view span a few thousand kilometres up to 10²¹ km without the jitter you'd get from 32-bit floats. The renderer is a custom Three.js engine; the UI is React and Zustand, with a small Express server for the Grok endpoints.

The data comes from NASA/JPL Horizons (planet positions), the HYG star database, SIMBAD (parallaxes), the NASA Exoplanet Archive, and Wikipedia and Wikimedia Commons (summaries and images). A TypeScript pipeline in `scripts/data/` pulls all of it and bundles it into a few megabytes.

We tried not to make numbers up. If a star's parallax error is above 20%, you can still search for it, but you can't route there. Galaxies far enough away that cosmic expansion matters get no travel time at all, because "how long at light speed" stops being a meaningful question. AI-generated images are labeled as AI.

The full feature list, keyboard shortcuts and science notes are in [docs/FEATURES.md](docs/FEATURES.md). The code structure is described in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Team

Diyar Niyazov, Raj Iyer, Yijun Wang and Teddy Lampert.

## Credits

Planet textures are from Solar System Scope (CC BY 4.0), star positions from the HYG Database by Astronexus (CC BY-SA 4.0), and the sky panorama from NASA SVS Deep Star Maps. Images and summaries come from Wikipedia and Wikimedia Commons, and each card credits its own. The full source list is in [docs/FEATURES.md](docs/FEATURES.md#data-sources-and-credits).

GalaxyMaps isn't affiliated with Google.
