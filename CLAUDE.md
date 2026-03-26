# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**LBF Stock** is an internal inventory management app for Le Bras Frères (a metalworking company). It tracks steel profiles (profilés) and sheet metal (tôles), manages allocation requests, and enforces role-based access control. The UI is in French.

## Build & Development

There is **no build process**. This is a static vanilla JavaScript application with no bundler, no npm, no transpilation. Development is done by editing HTML/JS/CSS files directly and opening them in a browser.

- Open `index.html` directly in a browser for local testing
- For Supabase-dependent features, a local server is needed (use `python3 -m http.server 8080` or similar) to avoid CORS issues when loading JSON files
- Deployment: upload the entire folder to SharePoint/OneDrive Entreprise

There are no lint, test, or build commands.

## Architecture

### Technology

Pure vanilla JS (no framework, no npm), HTML5, CSS3. Uses native browser APIs: `fetch`, `sessionStorage`/`localStorage`, `crypto.subtle` (SHA-256).

### File Structure

- `auth/auth.js` — authentication, session management, RBAC guards
- `js/stock.js` — main inventory module (profiles & sheets)
- `js/bibliotheque.js` — steel sections library browser
- `js/supabase.js` — thin Supabase REST API wrapper
- `views/stock.html` — inventory UI
- `views/bibliotheque.html` — library UI
- `views/comptes.html` — user management UI (admin only)
- `data/*.json` — local data files (users, stock, sections, sheets, requests)

### Data Layer

Three-tier fallback:
1. **Supabase** (primary, configured in `js/supabase.js`)
2. **localStorage** (for pending local changes: `lbf_stock_modifs`, `lbf_demandes`, `lbf_users_modifs`)
3. **Static JSON files** in `data/` (offline/dev fallback)

### Authentication & RBAC

`auth/auth.js` handles login via `data/users.json` or Supabase. Sessions are stored in `sessionStorage` (cleared on browser close). Passwords are SHA-256 hashed using WebCrypto.

Three roles:
- `consultation` — view + request
- `gestion` — view + request + add/edit (changes require admin validation)
- `administration` — all rights + validate changes + manage users

Call `requireAuth(['gestion', 'administration'])` at the top of protected pages.

### Validation Workflow

Changes made by `gestion` users are marked `statut: "en_attente"` and must be approved by an `administration` user before becoming visible in the official stock.

### Data Models

**Stock bar item** (from `data/stock.json`):
```json
{
  "id": "BAR-0001",
  "categorie": "profil",
  "section_type": "IPE",
  "designation": "200",
  "longueur_m": 6.00,
  "poids_ml": 22.4,
  "poids_barre_kg": 134.4,
  "chantier_origine": "Brest A",
  "lieu_stockage": "Rack 1",
  "disponibilite": "disponible",
  "chantier_affectation": null,
  "statut": "valide",
  "date_ajout": "2025-01-15",
  "ajoute_par": "p.dupont",
  "valide_par": "admin"
}
```

**Section spec** (from `data/sections.json`): families include IPE, IPN, HEA, HEB, HEM, UPE, UPN, Cornière (L), Tube, Plat. Fields: `hauteur`, `largeur`, `epaisseur_ame`, `rayon`, `poids_ml`.

### Supabase

URL and anon key are hardcoded in `js/supabase.js`. The anon key has row-level security restrictions. Do not expose the service role key.
