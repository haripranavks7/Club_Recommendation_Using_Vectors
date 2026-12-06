# VIBE//VECTOR

An interactive VIT Chennai club-discovery website. Students set seven preferences and the site ranks clubs using vector math, then visualises the comparison in an animated space scene.

## Features

- Seven serpentine preference controls: tech, creative, language, physical activity, time load, competition, and collaboration.
- Ranked club recommendations using cosine similarity.
- Interactive vector stage and explainable dot product, magnitude, cosine, and projection calculations.
- Procedural Three.js galaxy-to-black-hole scroll animation.
- Responsive layout with keyboard-accessible range inputs.

## Run locally

The site is static and needs no build step. Serve this folder with any local static server, for example:

```bash
python3 -m http.server 4173
```

Then open `http://127.0.0.1:4173`.

## Project files

- `index.html` — page structure and accessible labels.
- `styles.css` — interface, controls, responsive layout, and cursor design.
- `webgl.css` — canvas-specific styles.
- `app.js` — club data, recommendation calculations, SVG visualization, and Three.js scene.
- `VIBE-VECTOR-Maths-Report.md` — plain-language explanation of the recommendation maths.

## Recommendation model

Each student and club is represented by a seven-number vector. Values are centred around the neutral value of 5, then the app calculates a dot product and vector magnitude and uses cosine similarity to rank clubs by directional alignment. Read the [maths report](VIBE-VECTOR-Maths-Report.md) for a simple explanation.

## Deployment

The project is a static site and can be deployed directly to Vercel. No environment variables or server build settings are required.

## Notes

Club profiles are illustrative. They should be reviewed with club representatives before presenting the results as official VIT Chennai recommendations.
