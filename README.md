# Cloudinary Shoppable Video Showcase

A Next.js storefront demo with clickable video hotspots and a responsive product drawer.

**Original project and implementation:** [musebe/Shoppable-Video-Demo-Next.js-Cloudinary](https://github.com/musebe/Shoppable-Video-Demo-Next.js-Cloudinary) by **musebe** and the upstream contributors. This standalone adaptation changes the repository name and README. The original code and commit history are retained.

![Original storefront screenshot](shoppable.png)

## Run locally

1. Use Node.js 20 and run `npm install`.
2. Create `.env.local` with your own Cloudinary configuration. See the [upstream environment guide](https://github.com/musebe/Shoppable-Video-Demo-Next.js-Cloudinary#-env-configuration) for the exact variables. Keep real credentials out of Git.
3. Run `npm run dev` and open `http://localhost:3000`.

## What it demonstrates

The player exposes product hotspots alongside a mobile-friendly drawer. The demo includes instrumentation for playback and click events. It does not report actual A/B test results, production traffic, or conversion lift.
