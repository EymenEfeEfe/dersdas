# Dersdaş

Dersdaş is a responsive, Turkish-language front-end prototype for students to find study partners, ask for help, and earn optional points for personalizing their workspace.

## Open it

Open `index.html` in a modern browser. No package install or build step is needed. Profile settings, requests, points, folders, and local block choices are stored in that browser with `localStorage`.

## Deploy to Vercel

This project is a static site. It has no build command and needs no Node.js dependencies.

### Import with Git

1. Push the `dersdas` folder to a Git repository.
2. Import the repository into Vercel and set the project root to `dersdas` (or `outputs/dersdas` if you pushed the whole workspace).
3. Choose **Other** as the framework preset. Leave the build command empty and set the output directory to `.`.
4. Deploy. Vercel serves `index.html` at the site root and applies the headers in `vercel.json`.

### Deploy with the Vercel CLI

Run `vercel` from this folder to create a preview deployment. Run `vercel --prod` when you want a production deployment.

## What's interactive

- Anonymous nickname profile with grade, level, teaching topics, and help topics
- Subject choices for Biology, Physics, Science, Turkish, Math, Social Studies, History, Geography, Revolution History, Geometry, and English
- Match and request areas start empty; this prototype contains no seeded student profiles
- Help request board with written/audio request options; only requests created in this browser appear
- Help request form and offer-help flow
- Optional points shop for themes, badges, a folder slot, and a personal notes shelf
- Safety guidance, report/block flows, and responsive layouts

## Prototype boundary

This is a front-end demo with no sample student profiles. It does not create real accounts or connect students to one another. Messaging, voice calls, and screen sharing are intentionally shown as unavailable until a secure backend and moderation flow are built. Report and block actions in this version only change local browser data; they do not reach a moderation team.
