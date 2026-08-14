---
type: gotcha
captured: 2026-08-07
status: öppen (uppströmsbugg) — fungerande kringgång finns
---

# Vissa power-symboler gav ett oläsbart schema; `PWR_FLAG` gjorde det inte

Observerat med MCP-server v2.6.0 och KiCad 10.0.5.

## Symptom

Efter `add_schematic_component` med en riktig power-symbol går schemat inte längre att
öppna. `kicad-cli` säger `Failed to load schematic`, och VARJE MCP-schemaverktyg svarar
`No nets found in schematic.` — svaret liknar därför ett tomt schema snarare än ett
inläsningsfel.

## Bisektion

`add_schematic_wire` misstänktes först eftersom felet dök upp efter att trådar ritats. En
stegvis jämförelse mot samma fil uteslöt det:

| Steg | Går att ladda? |
|---|---|
| tomt schema | ja |
| + `Device:R` | ja |
| + `power:GND` | **NEJ** |
| + trådar | nej (redan oläsbart) |

Trådarna var oskyldiga. Testade sedan per symbol:

| Symbol | Laddar |
|---|---|
| `power:GND` | ❌ |
| `power:+3V3` | ❌ |
| `power:VCC` | ❌ |
| `power:PWR_FLAG` | ✅ |
| `Device:LED` | ✅ |

## Hypoteser som uteslöts

Kontrollerade jämförelser uteslöt flyttalsbrus i koordinaterna
(`92.71000000000001` — avrundade allt, laddar fortfarande inte), escapade citattecken i
`Description` (`\"GND\"` — strippade dem, laddar fortfarande inte), saknade `lib_symbols`
(alla placerade `lib_id` finns definierade), obalanserade parenteser (696/696), och
instansstrukturen (identiska tokens mot `Device:LED` som fungerar). `(power global)` är
dessutom giltig KiCad 10-syntax — KiCads egen `power.kicad_sym` använder den 101 gånger.

Det åtgärdbara beteendet är fastställt och reproducerbart; vidare parseranalys pausades.

## Kringgång — använd nätetiketter i stället

En etikett som heter `GND` är elektriskt identisk med en GND-symbol. Referensbygget
(3V3-LDO + avkoppling + lysdiod) når **noll ERC-överträdelser helt utan power-symboler**:

```
'nets': {'VI':'VBUS', 'VO':'+3V3', 'GND':'GND'}
```

`power:PWR_FLAG` behövs fortfarande och fungerar — servern skriver självmant ut vilka nät
som saknar den. Utan flaggor: 2 st `power_pin_not_driven`. Med: 0.

⚠️ `kicad-cli sch erc` avslutar med **0** även när den skriver `Failed to load schematic`.
Testa laddbarhet genom att leta efter den strängen i utdata — aldrig på exitkoden.

→ [[kicad-schematic-skill]] + [[kicad-mcp-server]]
