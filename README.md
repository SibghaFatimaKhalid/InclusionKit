# AccessiMart (InclusionKit)

An accessible online tech store and HCI adaptability platform built with **HTML5, Tailwind CSS, Vanilla JavaScript, and Supabase** (with automatic `localStorage` fallback).

> Evolved from the original **InclusionKit** HCI Topics 3 & 8 prototype into **AccessiMart** — adding role-based store management (`guest` / `user` / `admin`), two-way voice control, acoustic feedback, and cloud-synced accessibility profiles.

---

## Key Features

### 1. Storefront & Role-Based Workflows
- **Guest:** Browse products, filter by category, search, open product details, and adjust accessibility settings.
- **Signed-In User:** Multi-cue swatch selection (color + geometric symbol + text + visual/audio feedback), cart drawer, accessible checkout, order history, and cloud-synced accessibility profiles.
- **Admin (`role = 'admin'`):** Manage Store tab to add products (with compressed JPEG file upload) and delete database products.

### 2. Adaptability Engine (Accessibility Dock)
- **Color & Vision:** SVG matrix filters for Protanopia, Deuteranopia, Tritanopia, and Achromatopsia, plus Normal / High Contrast / Inverted modes.
- **Typography & Reading:** OpenDyslexic and Atkinson Hyperlegible fonts, zoom scaling (`100%–200%`), letter spacing, line height, reading guide ruler, and reduced motion.
- **Visual Haptics & Focus:** Tactile ripple waves, boundary collision recoil, synthetic Web Audio micro-tick, and customizable focus-visible ring themes (`vibrant-blue`, `high-contrast-yellow`, `cyber-magenta`, `pure-white`).

### 3. Two-Way Voice & Acoustic Engine
- Web Speech API voice commands with noise/pronunciation tolerance.
- Text-to-Speech (`speechSynthesis`) for product details and hover-to-read mode.
- Web Audio API cues (click, chime, confirm, error, whoosh, masking rain noise).

### 4. PWA & Offline Support
- `manifest.json` with relative `./` scope.
- `sw.js` (`accessimart-v17`) using a **network-first** strategy for local files with offline cache fallback.

---

## File Structure

```text
Project 2 InclusionKit/
├── index.html                  # Store, Settings, Admin views, dock, modals, SVG filters
├── manifest.json               # PWA manifest (AccessiMart)
├── sw.js                       # Network-first service worker (accessimart-v17)
├── supabase_schema.sql         # 8 PostgreSQL tables, RLS policies, role trigger, grants
├── css/
│   └── style.css               # Theme tokens, focus rings, haptic animations
├── js/
│   ├── config.js               # Supabase URL & publishable key configuration
│   ├── db.js                   # Supabase Auth/CRUD client + localStorage fallback
│   ├── state.js                # Reactive state manager & ARIA live announcer
│   ├── colorFilters.js         # SVG colorblindness filters & contrast modes
│   ├── typography.js           # Fonts, zoom, spacing, reading ruler, reduced motion
│   ├── visualHaptics.js        # Ripples, boundary flash, focus themes, micro-tick
│   ├── acousticEngine.js       # Web Audio sensory cues & masking noise
│   ├── voiceEngine.js          # Voice commands, TTS, hover-to-read engine
│   ├── store.js                # Catalog, swatches, cart, checkout, admin form
│   ├── workspace.js            # Views, presets, macros, analytics, reports, auth
│   └── app.js                  # Dock, shortcuts, modal focus traps, SW registration
└── SRS_Diagrams/               # Architecture, DFD, Use Case, Sequence, Activity, ERD
```

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Alt + A` / `?` | Toggle Accessibility Dock |
| `Alt + R` | Reset accessibility settings to defaults |
| `Escape` | Close active modal/drawer, dock, or Hover-to-Read |
| `Tab` / `Shift + Tab` | Navigate inside open modals and dock (focus-trapped) |
| `V` | Toggle voice assistant (outside text inputs) |
| `C` | Toggle high-contrast mode (outside text inputs) |
| `F` | Cycle font zoom scale (outside text inputs) |

---

## Supabase Setup
1. Open your Supabase project SQL Editor and run [`supabase_schema.sql`](./supabase_schema.sql).
2. Configure your URL and publishable/anon key in [`js/config.js`](./js/config.js) or via the in-app **Account & Cloud Sync** modal.
3. To promote a user to admin, update `accessibility_profiles.role = 'admin'` via the Supabase SQL Editor (`service_role` only; client self-elevation is blocked by trigger).

---

## License
Developed for Human-Computer Interaction (HCI) academic evaluation.
