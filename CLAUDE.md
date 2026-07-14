# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Wat dit is

Interne team-app voor **Den Bosch City** (DBC): maandelijkse "All Hands" / E3-overleg, inkomstenstromen-tracking, actiepunten en project-updates. Eén statische single-page app (`index.html`, ~4000 regels) met vanilla JS. Geen framework, geen build-stap. Backend = Supabase REST (anon key inline in de HTML). Hosting = Netlify (`dbc-allhands.netlify.app`), deployt vanaf `main`.

## Commands

- **Lokaal draaien:** launch-config `dbc-static` (via `preview_start` name), draait `node .claude/serve.js` op poort **8765** (statische server met SPA-fallback). Alternatief: elke statische server vanaf repo-root.
- **JS-syntax check:** `node --check index.html` werkt niet (HTML); knip een scriptblok naar een `.js` en `node --check` dat.
- **Geen** build / lint / test / package.json. Wijzig `index.html` direct.
- **Deploy:** commit + push naar `main`; Netlify bouwt automatisch. Commits volgen kort `update`-patroon.

## Architectuur (grote lijnen)

**Alles in `index.html`.** Password-gate → header met tabs → één `<script>` blok. Boot in `DOMContentLoaded` (onderaan): `syncUpdateMonthFromState` → `buildStreams` → laad actiepunten/projects/E3-meetings → `applyRouteFromUrl`.

- **Auth is nep / client-side.** Password-gate: plain compare `PW_PLAIN`, gezet in `localStorage.dbc_auth_ok`. Gebruikersidentiteit = `localStorage.dbc_naam` (naam kiezen, geen echte login). Alle data is voor iedereen toegankelijk zodra je binnen bent.
- **Routing:** client-side per tab via `SLUG_BY_TAB` / `TAB_BY_SLUG` en `history.pushState`. Netlify `_redirects` serveert `index.html` op elk pad (SPA-fallback). Tabs: `afspraken` (root), `dashboard`, `invullen` (slug `updates`), `e3`, `visie`, `overzicht` (slug `inkomstenstromen`).
- **Supabase-laag:** `SUPABASE_URL` + `SUPABASE_KEY` (anon, publiek) staan inline. Helpers `sbGet/sbInsert/sbUpdate/sbDelete` doen kale `fetch` naar `/rest/v1/<table>`. RLS is permissief: anon leest én schrijft. **Elke schrijfactie raakt gedeelde productie-data die de live team-app gebruikt** — wees voorzichtig; muteer bewust.

### Tabellen (Supabase)

- `e3_agenda` — agendapunten per meeting. Kolommen: `id, created_at, meeting` (YYYY-MM-DD), `vraag, doel, eigenaar, gewenst_resultaat, link, tijd, conclusie, sort_order`.
- `actiepunten` — `id, wie, taak, definition_of_done, deadline, status` (`done`/anders), `hulp_nodig, hulp_toelichting`.
- `updates` — project-updates per maand/persoon/stroom.
- `log` — event-log, gefilterd op `type`: `e3_voorvraag` (vragen vóór een agendapunt), `allhands_snapshot_marker` (welke meeting is afgesloten), `allhands_update_snapshot`.

### Meeting-datum systeem (belangrijk, niet-intuïtief)

Er is **geen datumveld** voor "de volgende meeting". Datums worden afgeleid:

1. **Berekend:** `secondFriday(year, month)` → `getE3MeetingOptions()` geeft de komende ~4 tweede-vrijdagen.
2. **Override per maand:** in `populateE3Meetings()` vervangt/voegt elke `e3_agenda.meeting`-waarde die in dezelfde maand valt maar afwijkt de berekende datum. **Dus een meeting verzetten = zorgen dat er ≥1 `e3_agenda`-row met de nieuwe datum bestaat.** "Datum wijzigen" (`applyCustomDate`) doet dit door bestaande rows van de oude datum naar de nieuwe te PATCHen — als er nog geen rows voor die maand zijn, persisteert de wijziging niet.
3. **Default-selectie:** de dropdown selecteert de eerste upcoming meeting *na* de laatste `allhands_snapshot_marker.meeting`. "Meeting afsluiten" (`markE3Afgelopen`) schrijft die marker + snapshot en schakelt door.
4. `localStorage.dbc_e3_meeting` onthoudt de keuze per gebruiker (alleen als het een geldige upcoming meeting ná de afgesloten is).

Twee **vaste agendapunten** zijn hardcoded (`Momentje van waardering`, `Updates uit de stad ...`) en gematcht op `(meeting, vraag)`; `saveVasteConclusie` doet find-or-create op dat paar.

### Datum-conventie

Gebruik `toLocalISODate(d)`, **niet** `toISOString()`. In CEST rekent `toISOString()` middernacht terug naar de vorige dag (bug die eerder de 2e vrijdag op de 11e i.p.v. 12e zette).

## Legacy

`apps-script-v3.js` = oude Google Apps Script backend (Sheets `E3`/`Actiepunten`/`Updates`/`Log` via `doPost`/`doGet`). **Vervangen door Supabase; niet meer in gebruik.** Namen als `loadActiepuntenFromSheet` en "Taken tab" in `index.html` zijn vestigiaal — ze lezen nu de Supabase `actiepunten`-tabel.
