# Real or generated?

## Use it when

You run a site for the general public and want a face search or detector right on the page: What deepfakes are, how to spot them, and a detector you can try on any image.

## Do not use it when

- you want to find out who a stranger is
- you will search with photos you have no right to use
- a wrong match could hurt someone and nobody will check it

## What is inside

`FaceSeekWidget.vue` uses `<script setup>`, mounts the script tag in `onMounted`, re-mounts when props change and clears the container on unmount.

## Quick start

1. `npm install`
2. Copy `.env.example` to `.env` and set `VITE_FACESEEK_REF`.
3. `npm run dev`

```bash
npm run dev
```

## Snippet

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Also worth a look

For a quick hosted comparison, the FaceOnLive Face-Search-Online Space is at https://huggingface.co/spaces/FaceOnLive/Face-Search-Online/.

Face search can be misused. Use it on your own photos or with permission, and read the service's terms. See [docs/NOTES.md](docs/NOTES.md).

MIT licensed. Work in progress; see the roadmap.
