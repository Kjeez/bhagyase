# WebAlchemy Invites (repo: Kjeez/bhagyase)

Animated Indian wedding invitation websites. Couples fill in a form, preview for free, pay once (Razorpay) to publish, and share the link on WhatsApp. Live at https://bhagyase.vercel.app.

## Stack
- Next.js 15 App Router, plain JavaScript (no TypeScript), `@/` points to the repo root.
- Supabase: Postgres (`supabase/schema.sql`) and auth (`@supabase/ssr`). The service-role key is used on the server only (`lib/supabaseAdmin.js`).
- Razorpay for payments (`lib/razorpay.js`, `app/api/pay/*`). Plans are in `lib/plans.js`.
- Fonts come from `next/font/google` in `lib/fonts.js`.
- Env vars are listed in `.env.example`. `.env.local` holds the real keys and is never committed. Setting `INVITES_FREE_PUBLISH=true` skips payment; it's on for Preview deploys only.

## Run
- `npm install`, then `npm run dev`. Run `npx next build` before committing.
- Port 3000 is often taken on Kunal's machine, so the dev server may run on 3001.

## Where things are
- `app/page.jsx` + `app/landing.css`: landing page. Its phone mockups use `components/HeartboundPhone.jsx`.
- `app/create`, `app/edit/[token]`: the editor (`components/InviteForm.jsx`) with the live preview (`components/LivePreview.jsx`). The edit page also lists every share link.
- `app/invite/[slug]/[[...view]]`: the page guests see. The demo invite is the slug `demo`, using `lib/demo.js`; add `?style=<template id>` to view it in another design.
- `app/preview/[token]`: draft preview. It takes `?side=bride|groom` and `?event=reception`.
- `lib/defaults.js`: `DEFAULT_DATA` and `mergeData()`. Every invite's data goes through `mergeData`, which also converts older field names.
- `lib/inviteView.js`: `viewOf(data, side, event)` works out what a given link shows: the name order, blessings, family rows, contacts, story chapters and reception. All templates use it.
- `lib/inviteSchedule.js`: schedule, venue tabs, RSVP choices and the Google Calendar link (used by Royal Palace and Heartbound).
- `components/invite/shared.jsx` (countdown, RSVP, music, scratch card) and `components/invite/extras.jsx` (blessings, story chapters, family block).

## Templates
They're registered in `lib/templates.js` and `components/InviteTemplate.jsx`. Each one's CSS is scoped under a root class:

| Template | Component | CSS | Root class |
|---|---|---|---|
| Heartbound (default) | `Heartbound.jsx` | `heartbound.css` | `.hx` |
| Marigold Mela | `MarigoldMela.jsx` | `marigold-mela.css` | `.mm-root` |
| Royal Palace | `RoyalPalace.jsx` | `royal-palace.css` | `.rx` |
| Emerald Noir | `EmeraldNoir.jsx` | `emerald-noir.css` | `.en-root` |

Every template must support:
- the side links (`/invite/slug/bride`, `/groom`);
- the reception-only link (`/reception`);
- a blessing per family (Ganesh / Ik Onkar / none; Ik Onkar also brings the Punjabi lines);
- story chapters, family and contacts.

Get all of these from `viewOf`, never straight from `data.groom` / `data.bride`.

Images live in `public/templates/<template>/`. The Heartbound hero photo is "moonrise" by @photographsbyashish on Unsplash (Unsplash Licence).

## Rules
- Ask Kunal before pushing, deploying to production, or deleting anything. Production deploy: `npx vercel deploy --prod --scope kjeezs-projects` (Vercel project `bhagyase`).
- Never touch the `kunal-webalchemy` or `kunalwebdesigner` Vercel projects.
- Work on branch `phase-1-sellable` (there's a PR into `main`). Run `git pull` first: several chats have pushed to this branch.
- Don't bundle stock music. Templates play only the couple's own song (`data.musicUrl`).
- `E:\bharti-harsh` is an outdated clone of Kjeez/bharti-harsh; don't push from it. The live Bharti-Harsh site comes from the copy in `Downloads\webalchemy-invites`.
- Refer to Kunal as they/them.
