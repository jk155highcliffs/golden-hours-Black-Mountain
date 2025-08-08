# Golden Hours at Black Mountain

Simple static photo gallery.

## Deploy (GitHub + Vercel)
1. Create a new GitHub repo and upload all files (including the `photos/` folder and `photos.json`).
2. In Vercel: Add New → Project → select the repo → Deploy.
3. Your site will be live in ~60 seconds.

## Add Photos
- Put images into `photos/` and add entries to `photos.json`:
  [
    { "title": "Sunrise — Aug 2025", "file": "sunrise-2025-08-01.jpg" }
  ]
- Upload the new files + updated `photos.json` to GitHub; Vercel redeploys automatically.
