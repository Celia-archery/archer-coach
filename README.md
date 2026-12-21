# AGA Archery Coach

A phone app for AGA archers. Archers can:
- Mark aiming spots on the bullseye at 10 m and 15 m, and on all six animals at 10–15 m, facing left or right.
- Score practice and competition rounds by typing their scores.
- Log how they feel and the weather before each session.
- Follow their progress and earn badges.

Up to 5 archers can share one phone, each with their own profile.

All data is saved **on the phone only**. Use *Archers → Download backup* now and then to keep a copy.

## Put it online with GitHub Pages

1. Sign in at github.com and click **New repository**. Name it, for example, `archery-coach`, set it to **Public**, and click **Create repository**.
2. On the new repository page, click **uploading an existing file**.
3. Unzip the app folder on your computer. Then drag **everything inside it** onto the page. That means `index.html`, `manifest.json`, `sw.js`, the two icons, this README and the whole `img` folder. Click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then click **Save**.
5. After a minute or two the page shows your link, for example `https://your-name.github.io/archery-coach/`. Share this link with archers and parents.

## Add it to a phone's home screen

- **iPhone (Safari):** open the link, tap the Share button, then tap **Add to Home Screen**.
- **Android (Chrome):** open the link, tap the ⋮ menu, then tap **Add to Home screen** or **Install app**.

After the first visit, the app works at the range even without signal.

## Updating the app

Upload the changed files to the same repository and commit. Archers' saved scores are not affected.
