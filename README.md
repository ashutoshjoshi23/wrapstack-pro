# WrapStack Pro

WrapStack Pro is a zero-backend, browser-based 9:16 vertical video and poster generator designed for developers, engineers, and builders to showcase their annual technical milestones and GitHub activity. Built entirely with vanilla JavaScript, HTML5 Canvas, and the Web Audio API, it renders and exports high-bitrate motion graphics directly on the client with no server processing required.

## Key Features

### Multi-Slide Motion Engine & Export
- **Deterministic Canvas Rendering:** Live preview and final video export share the same frame-accurate HTML5 Canvas rendering pipeline.
- **High-Bitrate Video Export:** Client-side recording via `MediaRecorder` supporting `1080x1920` (18 Mbps / 12 Mbps) and `720x1280` (10 Mbps) in `MP4` or `WebM` formats, with selectable durations of 15s, 30s, 45s, and 60s.
- **Summary Poster Export:** Instant 1080x1920 PNG export of the all-highlights recap slide.

### Five Distinct Layout Templates
- **Wrapped Wave:** Slanted kinetic ribbons with radial glow gradients and frosted cards.
- **Apple Bento:** Modular dark-mode grid tiles with structured highlight headers.
- **Cyber Matrix:** Monospace terminal chrome with deterministic binary rain background.
- **Swiss Poster:** High-contrast brutalist editorial layout on warm cream with bold display typography.
- **3D Spatial:** Perspective horizon grid with holographic framing.

### Dynamic GitHub Profile Integration
- Accepts any GitHub username or full profile URL via the public GitHub REST API.
- Imports profile avatar, public repository count, star/fork totals, follower metrics, recent commit activity, top programming languages, most starred project, and latest updated repository.
- Formats insights into structured, multi-point achievement slides with automatic hanging-indent wrapping and randomized bullet/numbered point styles on load.

### Audio Search & Waveform Trimmer
- **iTunes Song Search:** CORS-resilient JSONP integration with the Apple iTunes Search API for instant 30-second song previews.
- **Local Audio Upload:** Full support for custom MP3, M4A, and WAV files decoded via `AudioContext` and embedded directly into the exported video stream.
- **Interactive Waveform Trimmer:** Draggable start/end window handles to select and loop an exact segment of any track, alongside a built-in synthesized bassline option and mute export mode.

### Image Alignment & Developer DNA
- **Custom Image Controls:** Per-slide image upload with `Cover` / `Contain` fit modes, zoom, horizontal/vertical pan adjustments, and direct slide inspection.
- **2026 Dev DNA & Grind Index:** Analyzes keyword categories and GitHub metrics to assign a developer archetype and merit-based score displayed on the outro slide.
- **Stateless URL Sharing:** Serializes template, point style, GitHub handle, and slide text into Base64 URL query parameters (`?w=`) for instant sharing on static hosts without a database.

## Tech Stack
- **Frontend:** HTML5, CSS3 (Grid, Custom Properties), Vanilla JavaScript (ES6+)
- **Graphics & Video:** HTML5 Canvas 2D API, `captureStream()`, `MediaRecorder` API
- **Audio:** Web Audio API (`AudioContext`, `MediaStreamAudioDestinationNode`)
- **APIs:** GitHub REST API v3, Apple iTunes Search API (JSONP)

## Deployment
This project is contained in a single `index.html` file with no build step or external dependencies.

1. Clone or download the repository.
2. Open `index.html` locally in a modern browser, or deploy the folder directly to **Netlify Drop**, **GitHub Pages**, or **Vercel**.

## Author
**Ashutosh Joshi**
Pune, Maharashtra, India
- GitHub: [https://github.com/ashutoshjoshi23](https://github.com/ashutoshjoshi23)
- LinkedIn: [https://www.linkedin.com/in/ashutosh-joshi23/](https://www.linkedin.com/in/ashutosh-joshi23/)
