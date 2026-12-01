# Game Box Oman

The website for Game Box Oman in Muscat. It is a single static page that introduces the venue, its game modes and how to book.

## What is on the page

- A hero section with a background video (`hero-video.mp4`, with `hero.jpg` as the still image)
- The game modes: Battle Zone, Locked On, Family Wars, Goal Rush, Little Legends and Junior Champions
- Events: special occasions, corporate events and school visits
- A photo gallery of the venue
- A three-step guide to booking (Book, Show Up, Play) with a WhatsApp link

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, styles and scripts |
| `mode-*.jpg` | One image per game mode |
| `gallery-*.jpg` | Gallery photos (`*_old.jpg` are earlier versions kept for reference) |
| `hero.jpg`, `hero-video.mp4`, `gameplay.jpg` | Hero and gameplay media |
| `gamebox-flaticon.png`, `gamebox-text-font.png` | Icon and logotype |
| `.github/workflows/static.yml` | Deploys the site to GitHub Pages |

## Running locally

No build step is needed. Open `index.html` in a browser, or serve the folder so the video loads the same way it does online:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Deployment

Every push to `main` runs `.github/workflows/static.yml`, which publishes the repository root to GitHub Pages.
