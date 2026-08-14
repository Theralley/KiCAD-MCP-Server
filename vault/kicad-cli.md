# kicad-cli — skillen som täcker MCP-serverns luckor

Skapad 2026-08-07 som repository-shared vägledning.

Skriven mot kicad-cli **10.0.5** och MCP-server `v2.6.0-7-g0dc3ee8`. Se [[kicad-mcp-server]]
för gaplistan.

## Binären ligger inte i PATH

Binären ligger inne i KiCad-appaketet på macOS. Proba appaketets sökväg; hårdkoda inte
en viss installationsplats.

## Tre fakta som verifierades empiriskt (och motsade antagandet)

1. **Överträdelser fäller inte kommandot.** `sch erc` / `pcb drc` avslutar med **0** trots
   fel — bara `--exit-code-violations` ger nollskilt (uppmätt: **5**). Exit 0 betyder
   "kontrollen kördes", inte "designen är ren".
2. **ERC- och DRC-JSON har olika form.** ERC nästlar per blad:
   `[v for s in d["sheets"] for v in s["violations"]]`. En naiv `d["violations"]` gav
   **0 medan 4 fanns** — och läser som "rent". DRC är platt med tre separata listor:
   `violations`, `unconnected_items`, `schematic_parity`.
3. **Paritetsavvikelser är severity `warning`** — `--severity-error` ensamt döljer dem.

## Tre verifierade korrigeringar

- `pcb export step` **fallerar inte** på befintlig utfil utan `-f` — den skriver tyst över
  (exit 0). Det första utkastet dokumenterade motsatsen.
- Zonfyllnad påstods sakna MCP-motsvarighet — MCP:n **har** `refill_zones`. Bara den
  atomära "fyll + DRC i ett kommando" är CLI-unik.
- `-h` på `pcb render` är **överlastad**: bar `-h` skriver hjälp (exit 0), `-h 200` sätter
  höjd. Inte "betyder height, inte help".

Dessutom: `pcb render` skriver **mindre bild än begärt** — 640×480 → 616×448,
1600×900 → 1568×872. En nästan konstant inbuktning på ~24–32 px per dimension, alltså
INTE de "~8 %" granskaren angav (vid 1600×900 är det 2 %). Lita inte på exakta pixelmått.

## Regel som sparar mest omarbete

Kör aldrig routing innan ERC är ren, och kör `--schematic-parity` före varje fab-export —
det är enda kontrollen som ser att schema och kort glidit isär.

→ [[kicad-mcp-server]]
