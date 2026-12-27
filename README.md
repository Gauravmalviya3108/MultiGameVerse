# GameVerse

13 browser games in a single file: Chess, Ludo, Tic Tac Toe, Mind Game, Carrom, Archery, Darts,
Asteroid Launcher (real map), Snakes, Paint Hub, King in the Yard, Perfect Circle, Spend Elon's Money.

**Everything is inside `index.html`** (HTML + CSS + JavaScript). There are no other files to link,
so nothing can break when you upload it. No build step, no `npm install`.

## Publish on GitHub Pages (easiest)

1. Create a new repository on GitHub (for example `gameverse`) – Public.
2. Click **Add file → Upload files**, drag in `index.html` (and `.nojekyll` if you can), then **Commit changes**.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source** choose **Deploy from a branch**,
   Branch: **main**, Folder: **/ (root)** → **Save**.
5. Wait about a minute. Your site is live at `https://YOUR-USERNAME.github.io/gameverse/`.

### If you want to keep your existing Bolt repository
Don't use the repo root for Pages (Bolt's root `index.html` points to its own source files).
Instead put this `index.html` inside a folder named `docs/`, then in **Settings → Pages** choose
Branch **main**, Folder **/docs**.

(You can also replace Bolt's root `index.html` with this one – it runs fine in Bolt's preview too.)

## Notes
* Needs internet for: Google Fonts, the real map (Leaflet + OpenStreetMap/Esri tiles), place search,
  and the Wikipedia photos in "Spend Elon's Money". Without internet the games still run; the
  Asteroid Launcher falls back to a built-in globe and photos fall back to emoji.
* Scores and settings are saved in the visitor's own browser (localStorage).
* If you see an old version after updating, hard-refresh (Ctrl+Shift+R).
