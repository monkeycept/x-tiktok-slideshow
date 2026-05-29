# X.com → TikTok Slideshow

Turn X.com (Twitter) search results into a beautiful, auto-scrolling, TikTok/Reels-style vertical slideshow experience.

**Perfect for:**
- Image searches (`filter:images`)
- Video discovery (`filter:videos` or `filter:media`)
- Meme hunts, news images, aesthetic feeds, research
- Immersive vertical browsing of any search or timeline

---

## Features

- 🎥 **One-click TikTok Mode** — Floating button on any X page
- 📸 **High-quality images** — Auto-upgrades to original resolution
- 🖼️ **Multi-photo carousels** — Swipe between photos inside a single post
- ▶️ **Video posts supported** — Large thumbnail + one-tap "Play on X"
- ⏱️ **Auto-advance timer** — 3s–15s configurable, with smooth progress ring
- ⌨️ **Full keyboard control** — Arrow keys, Space, J/K, F, Esc, 1-9 filters
- 👆 **Touch & mouse gestures** — Swipe up/down, drag, wheel
- 🔎 **Smart filters** — All / Media only / Videos only + live text search
- 📈 **Load more** — "Capture more" button auto-scrolls the original timeline to load additional posts
- 💾 **Export** — Download captured posts as JSON or copy all links
- 🖤 **Premium dark UI** — True black TikTok aesthetic, distraction-free

---

## Installation Options

### Option 1: Chrome Extension (Recommended)

1. Download or clone this folder
2. Open Chrome → `chrome://extensions/`
3. Enable **Developer mode** (top right)
4. Click **Load unpacked**
5. Select the `extension/` folder
6. Go to x.com and start searching — a 🎥 button appears bottom-right

The extension only activates on `x.com` / `twitter.com` and requires no special permissions beyond reading the page.

### Option 2: Userscript (Tampermonkey / Violentmonkey)

1. Install [Tampermonkey](https://www.tampermonkey.net/) (or Violentmonkey)
2. Open the file [x-tiktok-slideshow.user.js](./x-tiktok-slideshow.user.js)
3. Click **Install** (or copy the entire file contents into a New Script)
4. Save and visit x.com

---

## How to Use

1. Go to **x.com/explore** or **x.com/search**
2. Enter a query (example: `cats filter:images`, `nature photography`, `filter:videos min_faves:500`)
3. Scroll the timeline a little so 10–30 posts load (the more the better)
4. Click the floating **🎥 TikTok Slideshow** button
5. Enjoy the vertical immersive feed:
   - **Auto-advance** is on by default (click the timer to toggle/pause)
   - Use ← → or swipe to browse manually
   - Click photos to open the high-res version in a new tab
   - Click any tweet's "Open on X" to view original
6. Use the **Capture more** button inside the viewer to load hundreds of results without leaving the slideshow

**Pro tips:**
- Use X advanced search operators for best results
- Combine with `min_faves:1000`, `since:2025-01-01`, `filter:images` etc.
- Press `F` for distraction-free fullscreen
- Press `?` inside the viewer to see all keyboard shortcuts

---

## Keyboard Shortcuts (inside Slideshow)

| Key          | Action                    |
|--------------|---------------------------|
| → / ↓ / J    | Next post                 |
| ← / ↑ / K    | Previous post             |
| Space        | Pause / Resume auto-advance |
| 1 / 2 / 3    | Filter: All / Media / Videos |
| S            | Toggle text search focus  |
| F            | Toggle fullscreen         |
| E            | Export current set        |
| ?            | Show help                 |
| Esc          | Close slideshow           |

---

## Technical Notes

- Works entirely client-side. No data leaves your browser.
- Uses stable `data-testid` attributes that X has kept consistent for years.
- Image URLs are rewritten to `name=orig` for maximum quality.
- Video posts show thumbnails from X's own media CDN (no video rehosting).
- Handles retweets, quoted tweets, and most normal content types.

**Limitations (by design for a lightweight tool):**
- Cannot autoplay X videos inline without API keys (opens original post instead — best experience)
- Only sees posts that are currently rendered in the DOM (use "Capture more")
- Promoted / ad tweets are automatically skipped

---

## Project Structure

```
x-tiktok-slideshow/
├── README.md
├── x-tiktok-slideshow.user.js          # Standalone userscript
└── extension/
    ├── manifest.json
    ├── content.js                      # Main logic + extraction
    ├── slideshow.js                    # Fullscreen viewer UI
    ├── styles.css
    └── icons/
        ├── icon16.png
        ├── icon48.png
        └── icon128.png
```

---

## Development

The code is vanilla JS, no build step needed.

To iterate:
- Edit `extension/content.js` + `extension/slideshow.js`
- Go to `chrome://extensions/` → click the reload icon on the extension card
- Refresh any x.com tab

Contributions, improvements, and forks welcome.

---

## License

MIT — do whatever you want. Make cool feeds.

---

Made for people who want to consume X visually, like a real video app. Enjoy responsibly.