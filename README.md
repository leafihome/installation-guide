# Leafi Nova installation guide

The step-by-step guide to installing a Leafi Nova, live at
https://leafihome.github.io/installation-guide/ (GitHub Pages, published from `main`).

The Leafi app opens `https://learn.leafihome.com/installation`, a Rebrandly redirect that points here.
The app has no copy of the guide, so changes go live as soon as they're pushed. No app release needed. (Jira: N20-457)

## Files

- `index.html`: the whole guide. Copy, step order and button labels are in the `SCREENS` list near the bottom.
- `media/`: compressed pictures (WebP, about 3x the on-screen size) and the intro video with its poster frame.
- `fonts/`: Figtree, the app's font.
- `guide.json`: the copy, flow and layout notes as exported from the Figma page "Guide v2 (N20-457)". It's for reference only; the page doesn't read it.

The original video and photos are on SharePoint, under Branding and Marketing › Product Photos › Installation Content.

## How the page works

- The intro video starts muted and loops as soon as the page opens. A poster frame shows while it loads.
- Each screen has its own address, such as `#s05`. The header arrow and the phone's back button go back one screen.
- The next screens' pictures load in the background, so tapping Next feels instant.
- "Done" tries to close the page. Where the browser doesn't allow that, a blue info alert says "You can close this page now."

## Editing

- To change text, edit the `SCREENS` list in `index.html`, then push to `main`. The live site updates in about a minute.
- To swap a picture, export it at 3x from Figma (345 pt wide for step photos), then convert it:
  `cwebp -q 78 picture.png -o media/<name>.webp`
  Update the picture's `w`/`h` (its on-screen size) in `SCREENS` if they changed.
- To re-encode the intro video from the original `.MOV`:
  `ffmpeg -i original.MOV -vf "crop=812:1478:8:0,scale=720:-2,fps=30" -c:v libx264 -preset slow -crf 28 -pix_fmt yuv420p -an -movflags +faststart media/intro.mp4`
  The crop matches the one used in Figma. Then grab a new poster frame:
  `ffmpeg -i media/intro.mp4 -frames:v 1 poster.png && cwebp -q 70 poster.png -o media/intro-poster.webp`

## Previewing locally

```bash
npx --yes http-server . -p 8458
```
Open http://localhost:8458 in a phone-sized browser window.
