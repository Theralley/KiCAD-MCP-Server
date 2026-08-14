---
type: gotcha
captured: 2026-08-07
status: fixat
---

# JLCPCB-databasen ligger i Application Support — en tom stubbe ger samma svar som inga träffar

Observerat med MCP-server v2.6.0 på macOS.

## Symptom

`search_jlcpcb_parts` svarar `No JLCPCB parts found matching your criteria. Try
broadening your search or check if the database is populated.` Det **läser som en dålig
sökfråga**, inte som en saknad databas. Man breddar söket, får samma svar, och tror att
JLCPCB saknar delen.

## Riktig orsak

Verktygen läser från plattformens datakatalog via `PlatformHelper.get_data_dir()`.
Repots egen `data/jlcpcb_parts.db` användes inte i den testade versionen.

En tom **48 KB-stubbe** skapas automatiskt vid första körningen, så filen finns, har rätt
tabeller (`components`, `components_fts`, …) och noll rader.

## Kontrollera alltid först

```bash
sqlite3 "<data-dir>/jlcpcb_parts.db" \
  "select count(*) from components"
```

En frisk databas har ~**7,16 miljoner** rader (≈4,2 GB). Eller via MCP:
`get_jlcpcb_database_stats` — den skriver ut sökvägen den faktiskt använder.

## ⚠️ Vid uppstädning

Den populerade `.db`-filen tog lång tid att ladda ner — **radera den aldrig** när gamla
kloner städas bort. Syskonet `jlcparts_cache/` (~5,9 GB) är däremot ren nedladdnings-
mellanlagring som `download_database()` själv tar bort med `_safe_rmtree(cache_dir)`
efter konvertering; den är trygg att slänga.

En populerad databas kan finnas kvar i en äldre installation medan den aktiva installationen har
en tom stubbe. Kontrollera och bevara databasen innan en äldre installation tas bort.

→ [[kicad-mcp-server]]
