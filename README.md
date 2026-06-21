# Memory Reel — Father's Day Card

## Deploy on Vercel (free)

1. Create a new GitHub repo, push these two things into it:
   - `index.html` (the card, at repo root)
   - `api/generate-story.js` (the serverless function)

2. Go to https://vercel.com → "Add New Project" → import that GitHub repo.
   No build settings needed — Vercel auto-detects the `/api` folder as serverless functions
   and serves `index.html` as a static file.

3. Before/after first deploy, go to:
   Project → Settings → Environment Variables → Add:
   - Name: `ANTHROPIC_API_KEY`
   - Value: your own Anthropic API key (from https://console.anthropic.com)
   - Apply to: Production, Preview, Development

4. Redeploy (Deployments tab → "..." → Redeploy) after adding the env variable,
   so the function picks it up.

5. Your public URL (e.g. `your-project.vercel.app`) will now work for anyone —
   the API key never reaches the browser, it stays on Vercel's server.

## Notes
- The story is always randomly generated around a father's quiet sacrifice —
  it does not use the "word / memory" field for the text itself.
- The bottom-right `@KeonHD_X` credit is fixed and appears on every generated card.
- Cost: each card generation is one short Claude API call (small, cheap —
  check current pricing at https://www.anthropic.com/pricing).
