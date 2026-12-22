# Lily Motion

A romantic, interactive flower-bloom experience built with vanilla HTML, CSS, JavaScript, and WebGL. Open the envelope to start the animation and reveal the signature.

<p align="center">
  <a href="https://shiny-douhua-a16fc2.netlify.app/"><strong>✨ Open the live experience</strong></a>
</p>

## Live demo

**[https://shiny-douhua-a16fc2.netlify.app/](https://shiny-douhua-a16fc2.netlify.app/)**

## Features

- Animated envelope introduction with a soft transition
- Procedurally rendered flower animation using WebGL
- Floating heart particles and a letter-by-letter signature reveal
- Responsive, full-screen presentation
- Optional local audio support and synchronized-text timing logic
- Graceful visual fallback when audio is unavailable

## Tech stack

- HTML5
- CSS3 animations and layout
- Vanilla JavaScript
- WebGL

## Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/TanvirAhmed97/Lily-Motion.git
   cd Lily-Motion
   ```

2. (Optional) Add an audio file that you own or are licensed to use:

   ```text
   assets/your-licensed-audio.mp3
   ```

3. Start a local web server:

   ```bash
   python -m http.server 8000
   ```

4. Open [http://localhost:8000](http://localhost:8000).

The visual experience works without an audio file. Audio is optional.

## Project structure

```text
Lily-Motion/
├── assets/                 # Optional local audio assets
├── .gitignore
├── index.html
└── README.md
```

## Media and lyric content

The public source repository intentionally excludes third-party music and copyrighted lyric transcripts from the supplied archive. The page references an optional local audio file instead. Add only media and text that you created or are authorized to distribute.

## Deployment

This is a static site and can be deployed on Netlify, GitHub Pages, or another static hosting provider. Set the publish directory to the repository root.
