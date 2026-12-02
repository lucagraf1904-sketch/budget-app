# Haushaltskasse (Budget-App)

Eigenständige Budget-App, vorher Teil von [essensplan-app](https://github.com/lucagraf1904-sketch/essensplan-app) (Speisekammer, Ordner `/budget`). Die Git-Historie ist übernommen.

- App: statische PWA (Vanilla JS, kein Build). Einstieg `index.html`, Demo ohne Konto: `?demo=1`.
- Einrichtung und Funktionen: `anleitung/budget-setup.md`.
- Tests: siehe `CLAUDE.md`.

## Verbindung zur Speisekammer (gleiches Supabase-Projekt)
| Was | Wo | Hinweis |
|---|---|---|
| Anmeldung, Haushalt, `my_household()` | `supabase/schema.sql` im Repo `essensplan-app` | Muss dort zuerst ausgeführt sein. Schnappschuss für Tests: `tests/budget/speisekammer-schema.sql` |
| Einkaufsvorschläge | Tabelle `log` (nur lesend) | Gehört der Speisekammer |
| KI (Police fragen, Bon-/Beleg-Foto) | Edge Function `ai` im Repo `essensplan-app` | Aktionen `policy`, Foto-Arten `expense`, `doc` |
| Supabase-Zugang | `config.js` | URL und Publishable Key, dürfen öffentlich sein |

## Automatik
`.github/workflows/supabase-update.yml` führt nach jedem Push auf `main`, der `supabase/budget.sql` ändert, die Datei in der Datenbank aus (wiederholbar, alles oder nichts). Einmalig nötig: GitHub → Settings → Secrets and variables → Actions → Secret `SUPABASE_DB_URL` (Supabase → Connect → Session pooler → URI, mit Passwort). Ohne Secret wird der Schritt übersprungen, dann `budget.sql` von Hand im SQL Editor ausführen.
