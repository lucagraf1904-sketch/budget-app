# Haushaltskasse (Budget-App)

Eigenes Projekt, getrennt von der Speisekammer (`essensplan-app`). Sprache der App und Doku: Deutsch.

## Aufbau
- Statische PWA ohne Build: `index.html`, `app.js` (Oberfläche), `store.js` (Supabase und lokal/Demo), `logic.js` (Rechenlogik), `policies.js`/`retrieval.js` (Verträge, Suche), `sw.js` (Cache; bei Dateiänderungen `CACHE` hochzählen).
- Datenbank: `supabase/budget.sql` (wiederholbar, löscht keine Daten).
- Anleitung: `anleitung/budget-setup.md`.

## Gemeinsam mit der Speisekammer (nicht hier ändern)
Gleiches Supabase-Projekt. `schema.sql` (households, my_household()), Tabelle `log` und die Edge Function `ai` gehören zum Repo `essensplan-app`. Änderungen daran dort machen. Dieses Repo behält nur einen Test-Schnappschuss (`tests/budget/speisekammer-schema.sql`).

## Tests
```
node --test tests/budget/*.test.mjs   # Rechenlogik
node tests/budget/e2e.mjs [ordner]    # Oberfläche im Demo-Modus (Playwright)
bash tests/budget/sql.sh              # Schema gegen lokalen Postgres
bash tests/budget/sql-migrate.sh      # Migration Version 8 → 9
```
