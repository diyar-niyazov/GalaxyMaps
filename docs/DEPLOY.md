# Deploying GalaxyMaps

The app is one Node process: the Vite build plus an Express server for `/api`. Grok features need `XAI_API_KEY` set wherever you deploy; everything else works without it.

## Heroku

The repo is a single Node web dyno: `Procfile` runs `npm start`, Heroku's Node buildpack runs `npm run build` automatically, and `.slugignore` keeps raw data, docs and scripts out of the slug. In production the server trusts Heroku's router for client IPs and redirects HTTP to HTTPS (WebXR and the share sheet need a secure context).

```
heroku create galaxymaps
heroku config:set XAI_API_KEY=...          # optional; never commit .env
git push heroku main
heroku domains:add galaxies.wiki
heroku domains:add www.galaxies.wiki
heroku certs:auto:enable                   # automated certificates need a Basic or higher dyno
```

`heroku domains` prints a DNS target for each hostname. At the DNS provider, point `www` at its target with a CNAME and the apex at its target with an ALIAS record.

## Vercel

The site is not static: `/api/*` (Grok chat, ephemeral voice tokens, text-to-speech, speech-to-text, image generation, status) runs as a Node serverless function. Vercel does not run Docker containers, so `npm run build:vercel` produces [Build Output API](https://vercel.com/docs/build-output-api/v3) output instead: the Vite build as static files, and the same Express app from `server/index.ts` bundled into one function at `/api`. `vercel.json` already points Vercel at that command.

```
npm i -g vercel
vercel link
vercel env add XAI_API_KEY production     # optional; paste the key when prompted, never commit it
vercel deploy --prod
vercel domains add galaxies.wiki
```

Optional variables (`XAI_CHAT_MODEL`, `XAI_IMAGE_MODEL`, etc. from `.env.example`) are set the same way. Voice works on serverless because the browser connects to xAI directly with a short-lived token from `/api/voice/session`; the key never leaves the function. The request rate limiter is in memory, so on Vercel it applies per function instance rather than globally. To check the output locally, run `npm run build:vercel` and inspect `.vercel/output/`.
