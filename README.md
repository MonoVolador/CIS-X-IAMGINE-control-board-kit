# Black Lion Control Board Kit

Static project kit reconstructed from the deployed dashboard at:

https://black-lion-control-board.vercel.app/

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Vercel settings:

- Framework preset: Vite
- Build command: `npm run build`
- Output directory: `dist`

## Upload to GitHub

```bash
git init
git add .
git commit -m "Reconstruct black lion control board kit"
git branch -M main
git remote add origin https://github.com/YOUR_USER/YOUR_REPO.git
git push -u origin main
```

After pushing, import the GitHub repository in Vercel and deploy with the settings above.
