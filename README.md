# Porter Man Hong Kong 香港搬運

A free 3D delivery game set in Hong Kong that runs in the browser. Load the van, beat the timer, ride the Star Ferry, lose the police and race your friends live, from Sham Shui Po to The Peak and Sha Tin.

![Porter Man Hong Kong](cover-1200x630.png)

## Play

- `index.html` is the website (landing page).
- `play.html` is the game.

Open either file in a browser, or turn on GitHub Pages (below) to get a public link.

## Put it online with GitHub Pages

1. In this repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, then **main** and **/ (root)**, and save.
3. After a minute the site is live at `https://<your-username>.github.io/porter-man-hk/`.

## Features

- 21 career nights with a story and a rival courier, plus Daily Challenge, Free Shift and Day Shift modes (Live Race needs the optional setup below)
- Kowloon, Hong Kong Island, The Peak, Tsing Ma Bridge, the airport, Tuen Mun and the New Territories
- Combos, drift boosts, alley jumps, police chases, Star Ferry and Peak Tram orders, minibus routes
- Garage upgrades, vehicles, paint jobs, decals, horns, depots and a monthly season track
- 30 hidden golden egg tarts and 10 lost cats, 54 badges
- Photo mode, replay clips, ghost challenge links and score cards for sharing
- Touch controls, tilt steering, gamepad support, Traditional Chinese, colour-blind and assist options

## Controls

| Key | Action |
| --- | --- |
| Arrow keys / WASD | Drive and steer |
| Space | Handbrake and drift |
| H / N / C | Horn, nitro, camera |
| F / R | Photo mode, save a clip |
| P or Esc | Pause |

## Online leaderboard and live races

Optional. See [LEADERBOARD-SETUP.md](LEADERBOARD-SETUP.md).

## Tech

One HTML file built on [three.js](https://threejs.org) r128 (loaded from cdnjs), with procedural audio through the Web Audio API. No build step.
