# Team Electro website

Plain HTML, CSS and JavaScript: no build step, no server. Open `index.html` in a browser to see it.

## Files
- `index.html`: the website, including the Ask Electro chatbot
- `game.html`: Electro Dash
- `img/`: logo, renders, team photos and sponsor logos

## Put it on GitHub Pages
1. Create a new public repository (for example `team-electro`) on github.com.
2. Upload everything in this folder (Add file › Upload files), keeping the `img` folder, and commit.
3. Go to Settings › Pages, set Source to "Deploy from a branch", choose `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<your-username>.github.io/team-electro/`.

## Common edits
- **Email address:** search `index.html` for `abhir.rao@saintolaves.net` and replace every copy.
- **Add a chatbot answer:** in `index.html`, find `const KB=[`. Copy one line, give it a new `id`, a short title `t` (shown as a button), the ways people might ask it in `q` (separated by `|`) and the answer in `a`. `r` lists up to three related ids.
- **Team members:** edit `const MEMBERS=` in `index.html`. Photos are `img/<name>.jpg`.
- **Game difficulty:** in `game.html`, `COURSE` is the track length, `COIN` and `HOLE` are the points.
