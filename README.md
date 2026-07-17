<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/6df88c87-671b-46f4-8e27-b0fd663c9b6a

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`


## FORGE Real Engine Upgrade

This version removes the Gemini API dependency and adds a local media engine.

- Image workflows use Canvas and produce real output blobs.
- Video and audio conversion use FFmpeg WebAssembly through `@ffmpeg/ffmpeg`.
- No file upload API or cloud storage is required.
- The FFmpeg runtime is loaded on demand from a public runtime URL the first time media processing is used; the user's file bytes are processed in the browser and are not sent to a conversion server.
- The server exposes only a local health endpoint and does not receive file contents.

Install and run:

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
npm start
```
