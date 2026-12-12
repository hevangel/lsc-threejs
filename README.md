# La Salle College 3D Campus · 喇沙書院

A self-contained, browser-based Three.js model of La Salle College at 18 La Salle Road,
Kowloon Tong, Hong Kong. The campus is reconstructed from local reference videos, satellite
imagery, terrain data, photographs, and research notes.

> *Fides et Opera* · Founded in 1932 by the De La Salle Brothers.
>
> Fan-made tribute. Not affiliated with La Salle College.

## Try it

The site is published on [GitHub Pages](https://hevangel.github.io/lsc-threejs/).

To run locally, start a static server from the project directory:

    node tools/dev-server.js .

Then open <http://127.0.0.1:8137>. The server supports local reference video playback.
The MP4 reference videos are gitignored and remain local. On GitHub Pages, flyovers use
their YouTube copies.

## Explore

- **Fly freely** to move around the campus in flight mode.
- **Walk** to explore at ground level.
- **Auto flyover A** follows the school-song aerial film.
- **Auto flyover B** follows the FPV drone film.

Flyover playback, pausing, and seeking control the camera position. Press `Esc` or a movement
key to take control.

| Input | Action |
|---|---|
| `W A S D` or arrow keys | Move |
| Mouse | Look around |
| `Space` | Fly up or jump while walking |
| `C` or `Ctrl` | Fly down |
| `Shift` | Move faster |
| `F` | Switch between walk and fly |
| `1` / `2` | Start flyover A / B |
| `Space` during a flyover | Pause or resume |
| `H` | Open help |
| `Esc` | Leave flyover or close help |

## Model and references

The model uses metre-based world coordinates, a Lands Department digital terrain model, and
batched Three.js geometry. It includes the classroom wings, two quadrangles, swimming pool,
sports ground, nearby streets, buildings, and Lion Rock.

Local source material and measurements are in `reference/`. The main research record is
[`reference/articles/RESEARCH_NOTES.md`](reference/articles/RESEARCH_NOTES.md). Reference
videos and extracted frames are local files and are not included in Git.

## Project structure

    index.html             App page and script loading order
    css/style.css          Interface styling
    js/lib/three.min.js    Vendored Three.js r149
    js/                    Textures, geometry, terrain, campus, context, controls, flyovers
    reference/             Local photos, data, videos, frames, and research notes
    tools/dev-server.js    Local static development server
    .github/workflows/     GitHub Pages deployment
    AGENTS.md              Coordinates, architecture, and maintenance guidance

There is no build step or package dependency. JavaScript files are classic scripts loaded in
order by `index.html`.

## Credits

- [Three.js](https://threejs.org), vendored under its MIT license.
- Campus measurements and reconstruction from the repository's cited reference materials.
