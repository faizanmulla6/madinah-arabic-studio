# Admin Guide: Updating Vocabulary Images

## 1. Replace an existing image
Save your new `.jpg`, `.png`, or `.webp` image in `public/photos/` using the **same filename** (e.g., `mosque.jpg`, `book.jpg`, `door.jpg`).

## 2. Remove an image
Delete the file from `public/photos/`, then run:
```powershell
cd "d:\Madinah book project\madinah-studio"
node scripts/sync-photos.mjs
```
Any broken `photo` reference in `src/data/vocabulary.json` is removed automatically and the card falls back cleanly to its emoji/icon.

## 3. Add a new image for any word
Drop the image into `public/photos/` named after either:
- The **English word slug** (e.g., `library.jpg`, `the-chair.png`), or
- The **exact vocab ID** from `src/data/vocabulary.json` (e.g., `b1-l1-l1-v2.jpg`)

Then run:
```powershell
node scripts/sync-photos.mjs
```
It links the image automatically.

## 4. Publish updated images to production
After updating images, rebuild and copy `dist/` into `madinah-studio-prod`:
```powershell
npm run build
```
Then push `madinah-studio-prod` to GitHub for Vercel to redeploy.
