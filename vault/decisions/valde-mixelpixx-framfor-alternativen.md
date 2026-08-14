---
type: decision
date: 2026-08-07
---

# Valde mixelpixx/KiCAD-MCP-Server framför alternativen

Jämförde fyra kandidater för att göra riktig schema- och kortdesign med Claude.

| Kandidat | Skriver schema? | Skriver PCB? | Utfall |
|---|---|---|---|
| **mixelpixx/KiCAD-MCP-Server** | ja | ja | **Vald** — 221 verktyg på v2.6.0 |
| lamaalrajih/kicad-mcp | nej | nej | Läs-/analysläge vid utvärderingen |
| mcpmarket "kicad-1" | — | — | Katalogpost; källrepo kunde inte identifieras |
| circuit-synth v0.12.1 | ja (schema) | licenskrav | PCB-generering inte tillgänglig i den testade versionen |

## Versionsbundna observationer

**lamaalrajih/kicad-mcp** erbjöd endast läs- och analysfunktioner vid utvärderingen.

**mcpmarket "kicad-1"** var en katalogpost. Vid utvärderingen gick posten inte att koppla
till ett verifierbart källrepo, så dess skrivfunktioner kunde inte bedömas.

**circuit-synth v0.12.1** utvärderades. PCB-generering krävde licens i den versionen,
samtidigt som `generate_kicad_project()` fortfarande hade `generate_pcb=True` som standard.
Det observerade utfallet var att schemafiler skrevs innan anropet returnerade `success: False`.
Round-trip-import och de agentdefinitioner som refererades i MCP-inställningarna kunde inte
verifieras i det testade källträdet.

## Inspiration som togs vidare

`mixelpixx/Konnect` har KiCad-workflow-skills med lib_id-tabeller,
rutnäts- och avståndskonventioner. Deras verktygsanrop går inte att återanvända (annat
`load_toolset`-API), men planeringsmönstret gick att använda: **planner/designer-delning
— en ren planeringsfas som fastställer varje (x, y) och nät innan någon fil rörs.**
Inte byggd ännu.

→ [[kicad-mcp-server]] + [[kicad-cli]]
