# Chessy

A classic-style chess site in a single `index.html`. No build step.

## Run it
Double-click `index.html`.

## Put it on GitHub Pages
1. Create a repo and upload `index.html` (and this README) to the root.
2. Repo **Settings → Pages → Build and deployment → Deploy from a branch**.
3. Choose `main` and `/ (root)`, then Save.
4. After a minute your site is live at `https://YOUR-NAME.github.io/REPO-NAME/`.

## Notes
- Accounts and ratings are stored in each visitor's own browser (localStorage). They are not shared between devices.
- Stoggyfish, Master and Grandmaster use the Stockfish engine, downloaded from cdnjs when you pick one of them.
- Friend games are peer-to-peer (WebRTC via PeerJS). The host must keep their tab open, and the free PeerJS cloud server only helps the two browsers find each other.
