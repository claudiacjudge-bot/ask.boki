# Transfer Checklist — My Concierge → Claude Code

Everything you need to move this project off Lovable and keep building in
Claude Code. Work top to bottom.

---

## Step 1 — Get the code

Option A (recommended): connect the Lovable project to GitHub (Project Settings
→ GitHub), then `git clone` it locally.
Option B: download the project as a ZIP and unpack it.

Then:

```bash
bun install     # or npm install
```

Do **not** copy `node_modules`, `bun.lockb`, or `.env` from a screenshot —
recreate `.env` in Step 3.

---

## Step 2 — Decide what happens to the backend

The app currently uses Lovable Cloud (a managed Supabase project). Two paths:

**A. Keep the same backend.** Ask Lovable support / use the Cloud tab to export
data; the managed project ref is embedded in `.env` and `supabase/config.toml`.
Note: on Lovable Cloud you do **not** have the Supabase dashboard, the service
role key, or the DB password — so this path only works if you can get the
project transferred to your own Supabase account.

**B. Fresh Supabase project (cleanest).** Create your own project at
supabase.com, then:

```bash
supabase login
supabase link --project-ref <your-ref>
supabase functions deploy parse-intent
supabase functions deploy places-search
supabase gen types typescript --linked > src/integrations/supabase/types.ts
```

Nothing to migrate data-wise: **the public schema is currently empty** (no
tables, no auth users, no RLS policies). All app data today is mock data in
`src/lib/mock-data.ts` plus `localStorage`.

---

## Step 3 — Recreate the keys

You need four credentials. The current ones are Lovable-managed and will not
work outside Lovable, so mint your own.

| Key | Where to get it | Where it goes |
|---|---|---|
| `VITE_SUPABASE_URL` + `VITE_SUPABASE_PUBLISHABLE_KEY` + `VITE_SUPABASE_PROJECT_ID` | Supabase → Project Settings → API | `.env` |
| `VITE_LOVABLE_CONNECTOR_GOOGLE_MAPS_BROWSER_KEY` | Google Cloud Console → Credentials → API key, restrict by HTTP referrer. Enable **Maps JavaScript API** | `.env` |
| `GOOGLE_MAPS_API_KEY` (server) | Second Google Cloud key, no referrer restriction. Enable **Places API (New)** | `supabase secrets set` |
| AI key | Google AI Studio → Gemini API key | `supabase secrets set GEMINI_API_KEY=...` |

`.env` template:

```env
VITE_SUPABASE_URL="https://<ref>.supabase.co"
VITE_SUPABASE_PUBLISHABLE_KEY="<anon key>"
VITE_SUPABASE_PROJECT_ID="<ref>"
VITE_LOVABLE_CONNECTOR_GOOGLE_MAPS_BROWSER_KEY="<browser key>"
VITE_LOVABLE_CONNECTOR_GOOGLE_MAPS_TRACKING_ID=""
```

(You can rename the two `VITE_LOVABLE_CONNECTOR_*` vars to anything you like —
just update the references in `src/components/RouteMapView.tsx` and
`src/pages/Adventure.tsx`.)

---

## Step 4 — Cut the two Lovable dependencies

1. **AI Gateway → direct Gemini.** In
   `supabase/functions/parse-intent/index.ts`, replace the
   `https://ai.gateway.lovable.dev/v1/chat/completions` call + `LOVABLE_API_KEY`
   header with either the Gemini OpenAI-compatible endpoint
   (`https://generativelanguage.googleapis.com/v1beta/openai/chat/completions`,
   `Authorization: Bearer $GEMINI_API_KEY`, model `gemini-2.5-flash`) or the
   native Gemini SDK. The tool/function-calling schema stays the same.
2. **Connector gateway → direct Places API.** In
   `supabase/functions/places-search/index.ts`, replace
   `https://connector-gateway.lovable.dev/google_maps/places/v1/places:searchText`
   with `https://places.googleapis.com/v1/places:searchText` and swap the two
   auth headers for a single `X-Goog-Api-Key: $GOOGLE_MAPS_API_KEY`. The
   field mask and response mapping are unchanged.

Optional cleanup: remove `lovable-tagger` from `vite.config.ts` and
devDependencies; delete the "auto-generated, do not edit" comment at the top of
`src/integrations/supabase/client.ts` since you now own that file.

---

## Step 5 — Verify locally

```bash
bun run dev          # http://localhost:8080
bun run lint
bun run test
```

Smoke tests, in order:

1. `/` — type "gym then cheap vegan lunch before 5pm" → tasks and constraint
   chips appear (proves `parse-intent` works).
2. Pick options → build route → map renders with pins and polyline (proves the
   browser Maps key works).
3. `/routes` → Bookings tab → WhatsApp / call / booking-link buttons open.
4. `/planner` → toggle Plan ↔ Nav; drag to reorder stops.
5. `/adventure` → allow location → avatar moves, XP ticks (proves
   `places-search` works).

---

## Step 6 — Prime Claude Code

Point Claude at these three files, in this order:

1. `CLAUDE.md` — the standing context file (stack, repo map, design rules).
2. `DoHere_MVP_Spec.md` — product spec, IA, data models, build plan.
3. `CLAUDE_CODE_BUILD_GUIDE.md` — bootstrap/deploy steps.

Suggested first prompts once it's running:

- "Add Supabase email auth plus a `profiles` table, and persist saved routes
  and bookings server-side, following the RLS rules in CLAUDE.md."
- "Add a PWA manifest and service worker so the app installs on Android."
- "Replace the localStorage adventure store with a synced `adventure_progress`
  table."

---

## What is NOT coming with you

- Lovable AI Gateway credits (you now pay Google directly for Gemini).
- The Google Maps connector (you now manage your own keys and quotas).
- Lovable preview hosting and the published URL — pick your own host
  (Vercel/Netlify/Cloudflare Pages; it's a static Vite build plus Supabase).
- Chat history and the Lovable edit UI.
