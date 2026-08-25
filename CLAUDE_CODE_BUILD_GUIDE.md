# My Concierge — Claude Code Build Guide

A hand-off guide for porting this Lovable project into a fresh Claude Code workspace. Paste this whole file into Claude Code as the initial context, then follow the steps.

---

## 1. Project Summary

**My Concierge** is a mobile-first PWA for intent-based local discovery, smart routing, and a gamified real-world exploration layer ("Adventure"). Users type natural language ("gym then vegan lunch under $20 near downtown"), the AI parses tasks + constraints, ranks nearby real-world places, and builds an optimized multi-stop route with WhatsApp / booking-link handoff.

**Primary market:** Nigeria / West Africa (Lagos beta). **Demo location:** Oakland, CA (37.8044, -122.2712).

---

## 2. Tech Stack

- **Frontend:** React 18 + Vite 5 + TypeScript 5 + Tailwind CSS v3
- **UI kit:** shadcn/ui (Radix primitives) + `lucide-react` + `framer-motion`
- **Maps:** `@vis.gl/react-google-maps` (Google Maps JS SDK)
- **Drag & drop:** `@dnd-kit/*`
- **State/data:** React Query, local component state, `localStorage` for adventure store
- **Backend:** Supabase (Postgres + Edge Functions in Deno)
- **AI:** Google Gemini via the Lovable AI Gateway (swap for direct Gemini API key when leaving Lovable — see §6)
- **Testing:** Vitest + Playwright (fixtures already scaffolded)

---

## 3. Repository Layout

```
src/
  App.tsx, main.tsx, index.css        # Design tokens live in index.css (HSL vars)
  components/
    BottomNav, IntentInput, HighlightedPrompt,
    PlaceCard, TaskCard, RouteOverview, RouteMapView,
    ConstraintsEditor, BookingsTab, NavLink
  pages/
    Home            # intent → tasks → pick options → route
    Discover        # category browse
    Routes          # saved routes + Bookings tab (filters/sort)
    Planner         # dual-mode Plan / Nav tactical view
    Adventure       # gamified GPS map (XP, streaks, garage)
    Profile, Index, NotFound
  lib/
    mock-data.ts           # seed places + types (Place, Booking, Task)
    parse-intent-ai.ts     # calls the parse-intent edge function
    constraints.ts         # scoring + matchReasons
    routing.ts             # nearest-neighbor TSP + time blocks
    places-search.ts       # wraps places-search edge function
    share-route.ts         # Google Maps directions URL + Web Share API
    adventure-store.ts     # XP/level/streak/vehicles (localStorage)
  integrations/supabase/
    client.ts              # DO NOT edit (auto-generated on Lovable)
    types.ts               # DB types (auto-generated)
supabase/
  config.toml
  functions/
    parse-intent/index.ts   # Gemini call → { tasks, constraints, highlights }
    places-search/index.ts  # Google Places text/nearby search proxy
```

---

## 4. Required Environment Variables

Create a project-root `.env` (Vite reads `VITE_*` at build time):

```env
VITE_SUPABASE_URL="https://<your-project>.supabase.co"
VITE_SUPABASE_PUBLISHABLE_KEY="<supabase anon key>"
VITE_SUPABASE_PROJECT_ID="<your-project-ref>"

# Google Maps JS SDK (browser key, restrict by HTTP referrer)
VITE_LOVABLE_CONNECTOR_GOOGLE_MAPS_BROWSER_KEY="<google maps browser key>"
VITE_LOVABLE_CONNECTOR_GOOGLE_MAPS_TRACKING_ID=""   # optional solutionChannel
```

Edge Function secrets (set with `supabase secrets set KEY=value`):

```
LOVABLE_API_KEY=<gemini gateway key>     # OR replace usage with GEMINI_API_KEY
GOOGLE_PLACES_API_KEY=<server key>       # server-side, no referrer restriction
```

If you leave Lovable AI Gateway, edit `supabase/functions/parse-intent/index.ts` to call Gemini (or OpenAI) directly with your own key and update the request URL + auth header.

---

## 5. Database / Backend Setup

The MVP runs almost entirely client-side with mock data — you only need Supabase for:

1. **Edge functions** (`parse-intent`, `places-search`).
2. (Optional) Auth + tables for persisted routes/bookings — schemas are outlined in `DoHere_MVP_Spec.md` (User, Place, Route, Booking, UserRoles).

When you add tables, follow the standard pattern:
- Store roles in a separate `user_roles` table with a `has_role()` SECURITY DEFINER function (never on `profiles`).
- Every `CREATE TABLE public.<x>` must be followed by explicit `GRANT` statements to `authenticated` / `service_role` (and `anon` only if a policy allows anon reads), then `ENABLE ROW LEVEL SECURITY`, then policies.

---

## 6. Local Bootstrap (Claude Code)

```bash
# 1. Install deps
bun install        # or: npm install / pnpm install

# 2. Create .env (see §4)

# 3. Run dev server
bun run dev        # http://localhost:8080

# 4. Deploy edge functions (needs supabase CLI)
supabase login
supabase link --project-ref <your-ref>
supabase functions deploy parse-intent
supabase functions deploy places-search
supabase secrets set LOVABLE_API_KEY=... GOOGLE_PLACES_API_KEY=...
```

Note: `supabase/config.toml` sets `verify_jwt = false` for `parse-intent` so the client can call it without a session. Change this if you require auth.

---

## 7. Design System

Defined in `src/index.css` as HSL CSS variables — do **not** hardcode Tailwind color utilities like `bg-white` / `text-black` in components; use semantic tokens (`bg-background`, `text-foreground`, `bg-primary`, `text-primary-foreground`, `bg-card`, `border-border`, `bg-secondary`, `text-muted-foreground`, plus `gradient-primary` and `glass` utility classes).

- Light theme: bg `220 25% 98%`, fg `220 25% 12%`
- Primary: teal `172 70% 40%`
- Accent: amber `36 95% 55%`
- Fonts: Space Grotesk (display), Inter (body)
- Motion: `framer-motion` for HUD, drawers, arrival celebrations

Adventure map re-themes dynamically via `MOOD_STYLES` in `src/pages/Adventure.tsx` (calm / stressed / energized / tired).

---

## 8. Feature Map (what's implemented)

| Feature | Entry point |
|---|---|
| Intent parsing (Gemini) with highlighted prompt + constraints | `IntentInput`, `HighlightedPrompt`, `parse-intent-ai.ts` |
| Manual option picking per task | `Home.tsx` |
| Constraint scoring + "Best match" chips | `constraints.ts`, `PlaceCard`, `ConstraintsEditor` |
| Nearest-neighbor route with time blocks | `routing.ts`, `RouteOverview`, `RouteMapView` |
| Bookings (WhatsApp / tel / booking URL) | `BookingsTab`, `PlaceCard` |
| Save + filter routes | `Routes.tsx` |
| Dual-mode tactical Planner (Plan ↔ Nav) | `Planner.tsx` |
| Adventure: live GPS, moods, XP, streaks, garage, discoveries | `Adventure.tsx`, `adventure-store.ts` |
| Share route via Web Share / clipboard | `share-route.ts` |

---

## 9. Suggested Claude Code Workflow

1. Paste this file + `DoHere_MVP_Spec.md` into the project as context.
2. Ask Claude Code to `bun install` and boot the dev server.
3. Verify `.env` values before touching any Google Maps / Supabase code.
4. Redeploy edge functions before testing intent parsing.
5. Migrate any Lovable-specific niceties (auto-generated `client.ts`, `types.ts`) into your own `supabase gen types typescript --linked > src/integrations/supabase/types.ts` flow.

---

## 10. Known Gaps / V2 backlog

- No auth or persisted user data yet (all client-side).
- WhatsApp integration is deep-link only (no Business API).
- Adventure state is `localStorage`-only (no cross-device sync).
- No offline/PWA install manifest wired up.
- MCP server, social zones, AR quests, wearable sync — all still greenfield (see roadmap in project memory).
