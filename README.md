# WrapStack Pro

WrapStack Pro is a client-side 9:16 vertical video and poster generator built for developers and engineers to highlight their annual technical milestones and GitHub activity. Developed with vanilla JavaScript, HTML5 Canvas, WebCodecs, and the Web Audio API, it renders and exports high-bitrate motion graphics directly in the browser without requiring a backend server.

Live Demo: https://ashutoshjoshi23.github.io/wrapstack-pro/

## Key Features

### Multi-Slide Motion Engine and Fast Offline Export
- **WebCodecs Hardware-Accelerated Rendering:** Performs offline frame-by-frame encoding using `VideoEncoder` (H.264) and `AudioEncoder` (AAC) paired with `mp4-muxer`, exporting 15s to 60s videos in seconds without real-time waiting, with an automatic `MediaRecorder` fallback for older browsers.
- **Deterministic Canvas Pipeline:** Live preview and exported output share the same frame-accurate HTML5 Canvas 2D rendering engine across 1080x1920 (14 Mbps / 8 Mbps) and 720x1280 (6 Mbps) presets.
- **Mobile Share, Poster, and Caption Export:** Integrates the native Web Share API (`navigator.share`) for direct mobile sharing alongside 1080x1920 PNG summary poster exports and one-click social caption copying.

### Five Distinct Layout Templates
- **Wrapped Wave:** Slanted fluid ribbons with radial glow gradients and frosted cards.
- **Apple Bento:** Modular dark-mode grid tiles with structured highlight headers.
- **Cyber Matrix:** Monospace terminal framing with a deterministic binary rain backdrop.
- **Swiss Poster:** High-contrast editorial layout on warm cream with bold display typography.
- **3D Spatial:** Perspective horizon grid with holographic framing.

### Dynamic GitHub Integration and Starter Presets
- **Profile, Heatmap, and Streak Sync:** Accepts any GitHub username or full profile URL to import avatars, repository counts, star and fork totals, top languages, annual contribution heatmaps, commit streaks, and featured projects.
- **Sample Mode and Role Quick Starters:** Provides a one-click sample profile alongside preset templates for AI Builders, Cybersecurity researchers, Students/Coders, and Indie Founders.
- **Structured Achievement Slides:** Automatically wraps multi-point highlights with hanging indents, detects relevant tech visuals, and applies configurable bullet or numbered point styles.

### Audio Search and Touch-Ready Waveform Trimmer
- **iTunes Song Search:** Uses CORS-resilient JSONP requests to the Apple iTunes Search API for instant 30-second track previews.
- **Local Audio Upload:** Decodes custom MP3, M4A, and WAV files via `AudioContext` and mixes the selected loop directly into the offline MP4 export.
- **Touch and Mouse Waveform Trimmer:** Supports both pointer and mobile touch dragging for start/end loop selection, plus a built-in 128 BPM synthesized bassline and mute export option.

### Image Alignment, Dev DNA, and Stateless Sharing
- **Custom Image Controls:** Supports per-slide image uploads with Cover and Contain fit modes, zoom, and horizontal/vertical pan controls.
- **2026 Dev DNA and Grind Score:** Evaluates slide keywords, annual commits, streaks, and repository metrics to generate a developer archetype and score on the closing slide.
- **Stateless URL Sharing:** Encodes template selection, point style, GitHub handle, and slide copy into Base64 URL query parameters (`?w=`) for database-free link sharing.

## Tech Stack
- **Frontend:** HTML5, CSS3 (Grid, Custom Properties), Vanilla JavaScript (ES6+)
- **Graphics and Video:** HTML5 Canvas 2D API, WebCodecs (`VideoEncoder`, `AudioEncoder`), `mp4-muxer` (ESM CDN), `MediaRecorder` API
- **Audio:** Web Audio API (`AudioContext`, `OfflineAudioContext`)
- **APIs:** GitHub REST API v3, Public GitHub Contributions API, Apple iTunes Search API (JSONP), Web Share API

## Deployment
This application is contained entirely within a single `index.html` file with no build step or external dependencies.

1. Clone or download the repository.
2. Open `index.html` locally in a modern browser, or deploy the folder directly to GitHub Pages, Netlify Drop, or Vercel.

## Author
Ashutosh Joshi — Pune, Maharashtra, India

- GitHub: https://github.com/ashutoshjoshi23
- LinkedIn: https://www.linkedin.com/in/ashutosh-joshi23/
