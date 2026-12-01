# Running studies

**A map of the photos I take while running, which are the starting point for my paintings.**

### [runs.inaedera.com](https://runs.inaedera.com)

When I run, I photograph things that catch my eye: light, a shape, a colour. Some of those photos later become paintings. This map brings the three together: where I ran, what I saw there, and what I painted from it.

## What you can do on the map

- **Follow the runs.** My runs are drawn as faint lines.
- **Open a photo.** Markers show where photos were placed along the way. Selecting one shows the photo, its caption, its date and the run it belongs to.
- **See what it inspired.** A photo that led to a painting names that painting.
- **Start from a painting.** Step through the paintings in the box at the bottom left with ‹ › or the arrow keys. Clicking one takes the map to the photos behind it and rings them in green.

## How it is made

| Part | Made with |
|---|---|
| Base map | [Leaflet](https://leafletjs.com) with Esri's World Light Gray Canvas |
| Run lines and photo markers | [D3](https://d3js.org) |
| Code and build | TypeScript and [Vite](https://vite.dev) |
| Runs | my Strava history |
| Look | Trirong and Quattrocento Sans, with colours from [inaedera.com](https://inaedera.com) |

The map is a static website on GitHub Pages. I prepare it in a private **studio**, a small editor that runs only on my own computer. There I import runs, place photos on them, write captions and link photos to paintings. Photos with GPS land on their spot, others are matched to a run by time or placed by hand. Publishing builds this site and pushes it here.

## Privacy

A map of someone's runs can reveal a lot, so the published version is reduced on purpose:

- the beginning and end of every run are cut off
- photo positions are rounded, and hidden or unplaced photos are left out
- images are checked for leftover GPS data before they are published
- original photos, raw runs and Strava credentials stay on my computer

## What is in this repository

Only the finished website, so the code here is compiled. The source code and the studio are not included.

| Path | What |
|---|---|
| `index.html` | the page |
| `assets/` | compiled code, styles and fonts |
| `data/` | published runs, photo and painting details |
| `img/` | published photos and paintings |

To look at it locally:

```sh
git clone https://github.com/karolinkas/running-studies.git
cd running-studies
python3 -m http.server 8000    # then open http://localhost:8000
```

## Using the images

The photos and paintings are my own work. Please [ask me](https://inaedera.com/pages/contact) before using them.
