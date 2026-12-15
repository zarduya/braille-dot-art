# Braille dot art

Turn any photo, word or shape into braille dot art: pictures made of tiny dots, like ⣿⡇⠁.

Live site: https://braille-dot-art.vercel.app

## What it does

- **Image:** drop, choose or paste a photo. It traces the edges into thin dot lines and adds light dot shading in the shadows.
- **Text:** type words and pick serif, bold or script lettering.
- **Shapes:** 20 ready-made shapes to start from.
- **Controls:** width, line detail, smoothing, shading, contrast, style (sketch, lines only, solid fill, fill + outline), dithering, background removal and invert.
- **Colours:** dot and background colour, or a transparent background.
- **Export:** download a PNG with real round dots, copy the image, or copy the dots as text.

Everything runs in the visitor's browser. Photos are never uploaded anywhere.

## How it works

The whole app is one file, `index.html`, with no build step and no dependencies. Each braille character is a 2×4 grid of dots, so the picture is resized to 2 pixels per character across and 4 down, and each pixel becomes one dot:

1. Convert to greyscale, clear a plain background by flooding in from the edges, and stretch the subject's tones to the full range.
2. Lines: blur slightly, find edges (Sobel), thin them to one dot wide, and keep the strongest with hysteresis so they stay connected.
3. Shading: dots for the darker tones, optionally dithered (Floyd–Steinberg, Atkinson, ordered or stipple).
4. Pack every 2×4 block of dots into one braille character (U+2800 to U+28FF).

## Run it locally

Open `index.html` in a browser. That's it.

## Deploy

The site is hosted on Vercel. Every push to `main` deploys automatically.
