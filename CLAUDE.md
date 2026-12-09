# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Cross-project design rules (stack, naming, visual identity/charte graphique, access model,
data-collection philosophy) live in
`D:\OneDrive\97 - IA\Anthropic\UrBizia\Regles Generales de Conception des Modules UrBizia.md` — read that first, this file only covers
what's specific to EkoMa.

## Public repository — standing restriction (2026-12-09, until `[S] Liaisons GitHub et Supabase — bureau` decides)

This repository and its GitHub Pages site are public. Do not add to it any UrBizia reference data (trees, lexique
content, IVER taxonomy, scales) nor any description of SIZeye, SIZguard or iruM: such data stays in the database behind
access rights. Do not change the repository's visibility from here, and never rewrite or delete its history.

## What this is

EkoMa is the UrBizia access portal: users sign in once with Supabase Auth, see the list of tools
they've been granted (`tool_access` table), and land on the one they click. It also hosts the
shared Administration panel (reference data used by several tools: acronymes/icônes, compétences,
lexique, bureaux d'études, profils utilisateur). No build step — static files, opened directly or
served by any static file server.

## Files

- `index.html` — markup only (login screen, tool list, admin panel, modals).
- `style.css` — all styling.
- `app.js` — all logic: sign-in, tool list rendering, admin panel CRUD. Loaded after the Supabase
  SDK (`<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2">`).
- `auth-gate.js` — **not used by EkoMa itself** (EkoMa has its own full login screen). This is a
  shared module published for satellite tools that are gated *behind* EkoMa: instead of showing
  their own login form, they show an "open this from EkoMa" overlay and defer the actual
  Supabase session check to this file. Consumed today by FBS and RFQ (repo
  `Functional-Breakdown-Structure`), loaded via `https://gibruga.github.io/EkoMa/auth-gate.js`.
  StatSan does **not** use it — it has its own lower-level auth implementation (raw `fetch()`
  against the Supabase REST API instead of the JS SDK); see StatSan's own CLAUDE.md.
  See the header comment in `auth-gate.js` for the calling contract.
- `sw.js` / `manifest.json` / `icon-*.png` — PWA plumbing.

## Architecture

`TOOLS` (in `app.js`) is the list of tools EkoMa can route to, keyed by the same string used in
`tool_access.tool` — note some keys are historical (`pointsan_desktop` for what's user-facing
called "StatSan") and are deliberately not renamed to avoid a data migration for a cosmetic change.

The Administration panel (`ADMIN_TOOLS`, `switchAdminTab`, `renderAdmin*`) edits reference data
shared across tools via Supabase tables directly (`acronymes`, `competences`, `lexique`,
`contractors`, `profiles`, `tool_access`) — there's no backend beyond Supabase (tables + RLS +
a couple of RPCs/Edge Functions such as `has_tool_access` and `admin-invite-user`).

Admin menu order (set 2026-11-30): Lexique, Acronymes, Profils utilisateur, Enfants, Entreprises / Administrations,
Gestion Parc Sanitaire, Compétences, Alertes. The « Modération » (`mod`) and « SitInZen · iruM » (`irum`) tabs were
removed from the menu — their code stays in `app.js` for later reuse inside iruM (Modération will join iruM; the
iruM vocabulary is not in `lexique` yet — as of 2026-12-06 no term has an iruM domain; when it comes, it is proposed with
`statut = 'proposé'` and validated by `[F] Vocabulaire — bureau`, never from here). The Lexique tab has a search box, domain
pills (cumulative filter + « Sans domaine »), a « Gérer les domaines » screen (create / rename-merge / delete), and
compact rows: a click opens the term's sheet, read-only by default (« Éditer » to modify, « Supprimer » there).
A domain pill can be dragged onto a row to attach that domain to the term, after a confirmation (HTML5 drag & drop:
mouse only, not touch). The 2026-11-30 backup of the former term↔domain links is in the Supabase table
`archive.lexique_domaines_20261130` (all links were cleared that day).

Proposal review (spec: transmission `[F] Vocabulaire — bureau → [B] EkoMa (code)`, 2026-12-09; `lexique.statut` =
`proposé` | `validé` | `rejeté`): the « Lexique » tab shows the number of pending proposals (« Lexique (5) »); a status
filter (Validés default · Proposés · Rejetés · Tous) combines with search and domain pills; proposed/rejected terms carry
an orange / struck grey tag. A proposed term's sheet has Valider / Modifier puis valider / Rejeter (reason mandatory,
appended to `contextualisation` as « Rejeté le JJ/MM/AAAA : motif ») and a rejected one has « Remettre en proposition »
(no direct validation). These buttons exist only when `isAdminUser`; RLS (`fbs_ref_write`) enforces it server-side and
is not changed from here (that belongs to `[S] Liaisons GitHub et Supabase — bureau`). Writes use `.select()` and check the
returned rows, because a RLS-blocked UPDATE returns no error. A rejection never deletes the row.

Lexique editing is deliberate (GBG, 2026-12-06): the admin screen stays an editor so existing definitions can be
corrected; new terms are created `statut = 'proposé'`. Every insert/update/delete on `public.lexique` is recorded
automatically by the trigger `lexique_journal_trg` into `public.lexique_journal` (date, operation, `lexique_id`,
`expression`, `avant`/`apres` as JSON, `auteur` = auth user, null for SQL-editor edits; no-op updates are skipped;
read access = `has_tool_access('fbs','admin')`). The `ub-vocabulaire` skill itself reads `lexique` live, so an edit is
effective at its next reading; the journal tells the Vocabulaire bureau *what* changed since its last reading.

`loadEkomaLogo()` fetches the vector logo from `acronymes` (id `EkoMa`) so the visual identity can
be updated without a deploy; the CSS `.logo:empty` rule is the silent fallback while that loads.

## Conventions specific to this codebase

- French throughout: UI strings, comments, domain terms.
- No framework, no bundler — `app.js` is one global script, DOM built via a small `makeEl` /
  `appendChildren` helper pair rather than `innerHTML` string-building for the admin panel.
