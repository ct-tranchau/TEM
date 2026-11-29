# TEM particle class editor

Web tool for reviewing and correcting the automatic morphotype classes of virus particles
segmented in TEM micrographs (379 frames, 6503 particles, segmentation v5.7).

**Open the tool:** https://ct-tranchau.github.io/TEM/

## How to use

1. Download the `matlab_bundle_all` folder (shared separately via OneDrive) and unzip it.
2. Open the tool link above in Chrome or Edge.
3. Click **Open images folder** and choose `matlab_bundle_all/images`.
   The images are read by your browser from your own computer; nothing is uploaded.
4. Review the particles:
   - **Click** a particle to select it, **1-8** to set its class, **Enter** to accept it as it is
   - **Shift+click** several pieces of one particle, then **M** to merge them (**M** again to unmerge)
   - **Tab** next particle (flagged ones first), **N / P** next / previous image
   - **Scroll** to zoom, **drag** to pan, **0** to fit the image, **U** to undo
5. Your work is saved in your browser automatically, but **click Download CSV at the end of every
   session** and send that file back: it is your annotation. **Load CSV** restores it, e.g. on
   another computer or browser.

## Classes

| Key | Class |
|---|---|
| 1 | spherical |
| 2 | bacilliform |
| 3 | elongated |
| 4 | filamentous |
| 5 | irregular |
| 6 | m1_defect |
| 7 | not_virion |
| 8 | unsure |

## Offline use

Download this repository (Code → Download ZIP), put `index.html` and `data.js` inside
`matlab_bundle_all` next to its `images` folder, and double-click `index.html`.
