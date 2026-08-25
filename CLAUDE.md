# CLAUDE.md — My Concierge

Context file for Claude Code. Read this first; it describes the whole app, its
current state, and the rules to follow when extending it.

---

## 1. What this app is

**My Concierge** (working name: DoHere) — a mobile-first PWA for intent-based
local discovery, constraint-aware place ranking, multi-stop route optimization,
and a gamified real-world exploration layer ("Adventure").

Flow: user types natural language ("nails, then cheap vegan lunch before 5pm
near downtown") → AI extracts tasks + constraints → real places are fetched and
ranked against those constraints → user picks options → an optimized route with
time blocks is produced → booking handoff via WhatsApp / phone / booking URL.

- Target market: Nigeria / West Africa (Lagos beta). WhatsApp is the primary
  booking channel because most local businesses have no booking API.
- Demo/default location: Oakland, CA (37.8044, -122.2712).

---

## 2. Stack (as built)

| Layer | Choice |
|---|---|
| Framework | React 18 + Vite 5 + TypeScript 5 |
| Styling | Tailwind CSS v3 + shadcn/ui (Radix) + `tailwindcss-animate` |
| Icons / motion | `lucide-react`, `framer-motion` |
| Maps | `@vis.gl/react-google-maps` (Google Maps JS SDK) |
| DnD | `@dnd-kit/core`, `/sortable`, `/utilities` |
| Data | `@tanstack/react-query`, local state, `localStorage` |
| Router | `react-router-dom` v6 |
| Backend | Supabase (Edge Functions, Deno). **No tables yet** — public schema is empty |
| AI | Gemini via Lovable AI Gateway (`google/gemini-3-flash-preview`) |
| Tests | Vitest (+ jsdom, Testing Library), Playwright scaffolded |

Node 20+ recommended. `bun` lockfile present (`bun.lock`), plus `package-lock.json`.

---

## 3. Repo map

```
src/
  App.tsx                 # routes: / /discover /routes /planner /adventure /profile
  main.tsx, index.css     # index.css holds ALL design tokens (HSL vars)
  components/
    BottomNav, NavLink
    IntentInput            # prompt box
    HighlightedPrompt      # renders prompt w/ colored task+constraint spans, inline edit
    TaskCard, PlaceCard    # PlaceCard shows match reasons + "Best match" badge
    ConstraintsEditor      # add/remove constraints, triggers live re-rank
    RouteOverview          # reorder/remove stops, timeline, save, share
    RouteMapView           # Google Map w/ pins + animated polyline
    BookingsTab            # booking lifecycle + WhatsApp/tel/URL actions
    ui/                    # shadcn primitives (unmodified)
  pages/
    Home (235)         # intent → tasks → pick options → build route
    Discover (50)      # category browse
    Routes (261)       # saved routes + Bookings tab, filters/sort
    Planner (731)      # dual-mode tactical view: Plan (light, DnD) ↔ Nav (dark, map)
    Adventure (457)    # GPS avatar, mood map themes, XP/levels/streaks, garage
    Profile, Index, NotFound
  lib/
    mock-data.ts (267)      # Place/Task/Booking types + seed data  ← source of truth for models
    parse-intent-ai.ts (57) # calls parse-intent edge fn
    constraints.ts (157)    # scoring + matchReasons
    routing.ts (157)        # nearest-neighbour TSP + time blocks
    places-search.ts (83)   # calls places-search edge fn
    share-route.ts (48)     # Google Maps dir URL + Web Share API
    adventure-store.ts(124) # XP/level/streak/vehicles in localStorage
  integrations/supabase/
    client.ts, types.ts     # auto-generated on Lovable; regenerate yourself after leaving
supabase/
  config.toml               # parse-intent has verify_jwt = false
  functions/parse-intent/index.ts    # Gemini tool-call → { tasks[] w/ constraints, highlights }
  functions/places-search/index.ts   # Google Places (New) searchText proxy
```

Docs already in repo: `DoHere_MVP_Spec.md` (IA, schemas, 10-week plan),
`CLAUDE_CODE_BUILD_GUIDE.md` (bootstrap steps), `TRANSFER_CHECKLIST.md`.

---

## 4. Environment

`.env` at project root (Vite reads `VITE_*` at build time):

```env
VITE_SUPABASE_URL="https://<ref>.supabase.co"
VITE_SUPABASE_PUBLISHABLE_KEY="<anon key>"
VITE_SUPABASE_PROJECT_ID="<ref>"
VITE_LOVABLE_CONNECTOR_GOOGLE_MAPS_BROWSER_KEY="<maps browser key, referrer-restricted>"
VITE_LOVABLE_CONNECTOR_GOOGLE_MAPS_TRACKING_ID=""   # optional
```

Edge function secrets (`supabase secrets set K=V`):

```
LOVABLE_API_KEY        # Lovable AI Gateway key — replace with GEMINI_API_KEY if leaving Lovable
GOOGLE_MAPS_API_KEY    # server key, no referrer restriction (used by places-search)
```

Current values live in the Lovable project's `.env` and connector settings.
The two Google keys and the gateway key are Lovable-connector-managed, so on a
new host you must mint your own in Google Cloud Console (enable: Maps
JavaScript API, Places API (New)) and in Google AI Studio.

---

## 5. Known gaps (V2 backlog)

- No auth, no persisted user data — routes/bookings are mock + local state.
- Public DB schema is empty; models exist only as TS types in `mock-data.ts`.
- WhatsApp is deep-link only (`wa.me`), no Business API.
- Adventure progress is `localStorage`-only, no cross-device sync.
- No PWA manifest / service worker / offline support.
- Not started: MCP agent integrations, social zones, AR quests, wearable sync,
  smart-city events, push notifications.

---

## 6. Rules when extending

- **Design tokens only.** All colors/gradients/shadows are HSL CSS vars in
  `src/index.css`. Never hardcode `bg-white`, `text-black`, `bg-[#...]`.
  Use `bg-background`, `text-foreground`, `bg-primary`, `bg-card`,
  `text-muted-foreground`, `border-border`, `.glass`, `.gradient-primary`,
  `.glow-primary`, `.safe-bottom`.
  Light theme: bg `220 25% 98%`, fg `220 25% 12%`, primary teal `172 70% 40%`,
  accent amber `36 95% 55%`. Fonts: Space Grotesk (display), Inter (body).
  The app is intentionally light-mode; only the Nav mode of Planner and the
  Adventure map go dark.
- **Mobile-first.** Every screen is designed for a ~390px viewport with
  `BottomNav` fixed; desktop is a centered column.
- If you add Postgres tables: put roles in a separate `user_roles` table with a
  `has_role()` SECURITY DEFINER function (never a role column on profiles),
  and for every `CREATE TABLE public.x` emit `GRANT`s → `ENABLE ROW LEVEL
  SECURITY` → policies, in that order.
- `src/integrations/supabase/client.ts` and `types.ts` were auto-generated.
  After migrating, own them: `supabase gen types typescript --linked > src/integrations/supabase/types.ts`.
- Adventure map re-themes via `MOOD_STYLES` in `src/pages/Adventure.tsx`.

---

## 7. Commands

```bash
bun install          # or npm install
bun run dev          # http://localhost:8080
bun run build
bun run lint
bun run test         # vitest
supabase functions deploy parse-intent
supabase functions deploy places-search
```
