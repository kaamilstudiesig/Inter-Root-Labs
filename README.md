# Inter-Root Labs website

Site for Inter-Root Labs, a software and media production studio. Live at https://inter-rootlabs.tech

Plain HTML with no build step. Tailwind CSS, Alpine.js, GSAP, Lenis and Splitting are loaded from CDNs, so you need to be online for it to look right.

## Run it

```bash
python3 -m http.server 8000   # http://localhost:8000
```

## Files

| File | What |
| --- | --- |
| `index.html` | Home: intro, about, process, testimonials, contact |
| `developers.html` | Software work, plus the GKF-WA platform page written for Meta's app review |
| `studio.html` | Video, social media and packages |
| `styles.css`, `script.js` | Left over from an older version; no page loads them. Each page carries its own styles and scripts |
| `images/` | Logos and pictures |
| `CNAME` | The custom domain. Don't delete it, or the domain stops working |

## Deploy

GitHub Pages serves this repo, so a push to `main` updates the live site.
