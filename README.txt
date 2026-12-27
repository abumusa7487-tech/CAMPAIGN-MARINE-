CAMPAIGN — Field Marshal's Study War Room (Final PWA Release)
=============================================================

Files Included:
- index.html            : Complete single-file offline-first web app (all 5 phases + QA hardened)
- manifest.webmanifest  : Installable Progressive Web App manifest
- sw.js                 : Offline-first cache-first Service Worker
- icon.svg              : Original heraldic PWA vector icon

1-Minute Deployment (Zero Build Step):
1. Netlify Drop: Unzip this folder and drag it onto https://app.netlify.com/drop
2. GitHub Pages: Push these 4 files to a repository and enable Pages on main/root.
3. Vercel: Deploy the folder as a static site (no framework preset needed).

Optional Live Co-Op (Allied HQ):
- Core study works 100% offline with zero login.
- To sync Allied HQ across devices, create a free Firebase Realtime Database and paste your
  https://<project>-default-rtdb.firebaseio.com URL inside Allied HQ -> Firebase Sync.
