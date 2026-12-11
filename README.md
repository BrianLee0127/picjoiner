# picjoiner

A small, single-page tool for building before/after comparison images, such as hairline progress from the left and right sides.

Everything runs in your browser. Photos are never uploaded anywhere.

## Use it

- **Online:** once GitHub Pages is on (see below), open `https://brianlee0127.github.io/picjoiner/`.
- **Offline:** download `index.html` and open it in any browser.

1. Click **Add photos…** and pick your shots. They fill the slots in reading order: Before·Left, After·Left, Before·Right, After·Right. You can also tap or drop a photo onto one slot.
2. Line up each photo: drag to move it, and scroll or pinch to zoom. Use **Tilt**, **⟳ 90°** or **Mirror** if you need them.
3. Turn on **Ghost the other photo** to see the matching before/after shot see-through on top of the selected one. That makes it easy to line up the hairline exactly.
4. Click **Download JPG**, or **Share…** on a phone.

Options: Left+Right / Left+Front+Right / +Top / single view, cell shape, before/after as columns or rows, gap, background, and editable labels (for example "Before" → "Jan 2026").

## Publishing with GitHub Pages

`.github/workflows/pages.yml` deploys the site on every push to `main`.
To turn it on once: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
Note: Pages on a *private* repo needs a paid GitHub plan (Pro/Team). On a free plan, make the repo public. Your photos are never in the repo, so that is safe.
