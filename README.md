# GIRMA

Personal site for Jonathan Girma: an Ethiopian-Canadian designer, engineer, and artist based in New York City.

The whole site is one screen and one object, a trading card. The front is a full-bleed photo. Drag it, tap it, or press the button below it and it spins over to the back, which has a short bio and a list of work. Email, Instagram, and Substack sit along the bottom.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The entire site: markup, styles, script, and the photo (embedded). |
| `favicon.svg` | Tab icon, a king of spades playing card. |

There is no build step and no dependencies to install. The only outside request is the Archivo font from Google Fonts, which falls back to Helvetica or Arial if it can't load.

## Run it locally

Open `index.html` in a browser. Or serve the folder:

```
python3 -m http.server
```

then visit `http://localhost:8000`.

## Deploy with GitHub Pages

1. Put `index.html` and `favicon.svg` in the root of the repo.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick your main branch and the `/ (root)` folder, and save.
4. The site goes live at `https://<username>.github.io/<repo>/` (or your custom domain, if you set one).

Browsers cache tab icons, so a hard refresh may be needed to see an updated favicon.

## How the card behaves

- **Drag** the card left or right, in either direction. When you let go it keeps spinning with your momentum and settles on a side with a small bounce. On a mouse, dragging up or down also tips it.
- **Tap** the card, or press **Press to flip**, and it turns one way.
- **Keyboard:** left and right arrows turn it either way. Escape returns to the front.
- On a mouse, the card tilts slightly toward the cursor while you hover over it.
- Whichever side faces away is hidden from keyboard and screen reader users.
- Users who prefer reduced motion get instant turns, with no spin or tilt.
- On small screens the bio on the back shortens to two sentences so the card doesn't need to scroll.

## Editing

Everything is in `index.html`, so use search to find what you need.

**Text.** The back of the card is the `.stats` block near the bottom of the markup.

- Bio: the `<p class="bio">` element. `.short` is the version shown on phones, `.more` is the longer version shown on larger screens.
- Work: the `<dl class="work">` list. Each row is a `<div>` with a `<dt>` (label) and a `<dd>` (description). Put each line in its own `<span>` to stack it.

**Links.** The `<nav class="actions">` block holds email, Instagram, and Substack.

**Colors.** Set at the top of the stylesheet:

```css
--fg:#f2f1ec;     /* page text */
--ink:#0d0d0d;    /* text on the card */
--cover:#e8e6df;  /* card stock */
--accent:#9db6c2; /* header band on the back */
```

**Photo.** The front photo is embedded in the file as a base64 WebP, which is why `index.html` is self-contained. To swap it, either replace the long `src="data:image/webp;base64,..."` on `<img class="photo">` with a path like `src="photo.jpg"` and add that file to the repo, or re-encode the new image and paste it in. The photo fills the card using `object-fit: cover`, so keep faces away from the very top and bottom. The focal point is `object-position: 50% 32%` in the `.photo` rule.

**Card feel.** In the `step()` function in the script, `0.000045` is the spring stiffness and `0.011` is the damping. Lower the damping for more bounce. `ang+v*160` in `end()` controls how far a flick carries.

**Grain.** The film grain on the card is two inline SVG noise filters on `.face::before` and `.face::after`. Lower their `opacity` for less grain.

## Requirements

Any current browser (Chrome, Safari, Firefox, Edge). The page relies on CSS 3D transforms and the `inert` attribute.

## License

No license is set. Add one if you want others to reuse the code.
