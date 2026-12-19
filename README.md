# Pulse

A cinematic landing hero for a real-time analytics product. Next.js 16, TypeScript, Tailwind CSS v4, GSAP ScrollTrigger.

## What it does

- A pinned scroll sequence drives the page: a 3D card rises into view, opens onto an iPhone mockup with live metrics, and hands off to the closing call to action.
- The phone tilts with the pointer, and the card lighting follows the cursor through CSS custom properties.
- Floating stat badges use backdrop blur; the buttons have layered press states.

## Run it

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and scroll.

## Structure

`src/app/page.tsx` renders the hero. The whole hero lives in `src/components/ui/cinematic-landing-hero.tsx` and takes its copy as props.

## Stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, GSAP 3 + ScrollTrigger, Base UI.

Built by Batın Topaloğlu — [elbatin.com](https://elbatin.com)
