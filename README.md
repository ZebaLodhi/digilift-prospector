# DigiLift Prospector

AI-powered lead generation tool that automates cold outreach for local service businesses. Users enter a location and business type; the tool finds prospects via the Google Places API and drafts customized outreach emails using the Anthropic Claude API.

**Live demo:** https://digilift-prospector.vercel.app

## How it works
1. **Setup** — user provides their own Google Places and Anthropic API keys (held in the browser session only, never stored server-side)
2. **Find prospects** — searches local businesses by type and area
3. **Draft emails** — generates tailored outreach copy per prospect
4. **Export** — review and send

## Tech
- Vanilla JS + HTML front end
- Vercel serverless function (`api/draft.js`) as a backend proxy to the Claude API
- Google Places API for prospect data
- Anthropic Claude API for email drafting
- Deployed on Vercel

## Note on API keys
Keys are entered client-side and passed per-request; nothing sensitive is committed to this repo.
