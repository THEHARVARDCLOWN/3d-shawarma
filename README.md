# 3D Shawarma Builder

A scroll-driven 3D page that builds a chicken shawarma one layer at a time, then rolls and wraps it. Drag sideways to spin it.

Live: https://theharvardclown.github.io/3d-shawarma/

- `index.html`: the whole page (three.js, loaded from a CDN)
- `tex/`: food textures. The bread and chicken come from Gemini images; the rest were generated with code.

To run it on your own computer, serve the folder (for example `python -m http.server`) and open `http://localhost:8000`. Opening the file directly will not load the textures.
