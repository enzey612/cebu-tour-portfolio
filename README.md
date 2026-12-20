# Cebu Educational Tour Portfolio — Lorenzo P. Peñarubia

A responsive React + Vite portfolio prepared for deployment on Vercel. The home cover uses a full-screen photographic hero with a dark overlay, oversized editorial serif typography, and a minimal top navigation inspired by the supplied reference.

## Run locally
1. Install Node.js (LTS).
2. Open this folder in VS Code / terminal.
3. Run `npm install`
4. Run `npm run dev`
5. Open the local URL shown by Vite.

## Deploy to Vercel
1. Upload this project to a GitHub repository.
2. In Vercel, choose **Add New → Project** and import the repository.
3. Vercel should detect Vite automatically. Use `npm run build` as the build command and `dist` as the output directory.
4. Click **Deploy**.

## Add or replace photos
- Put new image files inside `public/images/`.
- Update the image paths in `src/main.jsx` (for example `/images/my-photo.webp`).
- Commit and push the changes to GitHub; Vercel will redeploy automatically.

**Note:** Images selected from a browser upload cannot be permanently saved to a static Vercel site. To keep photos on the published portfolio, add them to `public/images/` and redeploy.

## Edit details
Update name, course, dates, email, company descriptions, destination captions, and reflection text in `src/main.jsx`.
