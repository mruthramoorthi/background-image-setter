# Smart Wall Color Selector

React + Vite starter app. Upload a wall photo, extract dominant color swatches, choose one, upload wallpaper texture, and apply it to pixels with similar RGB color. Adjust tolerance, blend strength, and pattern size, then download PNG.

## Run locally
Requires Node.js 18+ (20+ recommended).

```bash
npm install
npm run dev
```
Open the local URL Vite prints, usually http://localhost:5173.

Build: `npm run build`

## Limitation
Color similarity is not object recognition. Other objects with the same color may also change. For a more dependable version, add a manual wall polygon selection and brush/eraser mask; then apply the color mask only inside that region. Perspective transformation can be added after that.
