# Welcome to 88

Frost Creative Studio presents an immersive, motion-driven gallery experience designed for modern storytelling through art and sound.

## Overview

Welcome to 88 is a digital gallery that blends visual art, music, and motion into a single interactive environment. The platform is built to showcase original creations while creating a cinematic browsing experience.

## Core Experience

- Motion-based transitions powered by Framer Motion
- Minimalist, high-contrast visual design
- Integrated audio playback for immersive storytelling
- Gallery-first navigation focused on artwork discovery

## Tech Stack

- Next.js (App Router)
- React
- Framer Motion
- Tailwind CSS

## Local Development

Install dependencies:

```
npm install
```

Run development server:

```
npm run dev
```

Access locally:

```
http://localhost:3000
```

## Project Structure

- `src/data/artworks.ts` → controls gallery content
- `public/artworks` → image assets
- `public/audio` → sound files

## Managing Content

To update the gallery:

- Add/remove entries in `artworks.ts`
- Modify:
  - title
  - description
  - price
  - imageUrl

## Deployment

### Push to GitHub

```
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

### Deploy with Vercel

1. Go to https://vercel.com
2. Import repository
3. Auto-detect Next.js
4. Deploy

## Vision

This project is a foundation for a new type of internet presence.

## Notes

- Audio requires user interaction before playback
- Designed for local media hosting
- Scalable to external storage/CDN when needed
