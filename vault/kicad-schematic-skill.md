# kicad-schematic — skillen för schemadesign

Skapad 2026-08-07 som systerskill till [[kicad-cli]], som äger ERC/DRC-grindarna.

Skriven genom att **faktiskt bygga en krets** (3V3 LDO + avkoppling + lysdiod) via MCP:n,
inte från scheman. Testerna visade flera skillnader mellan verktygsbeskrivningarna och
det observerade beteendet i server v2.6.0 med KiCad 10.0.5.

## Struktur: planner/designer-delning

1. **Planera utan att skriva** — BOM, nätlista med exakta `referens/stift`, (x, y) på
   1,27 mm-rutnätet, vilka nät som är rails. Visa för användaren FÖRE första skrivningen.
2. **Bygg i ett anrop** — `batch_add_and_connect` med `nets`-map. 5 komponenter + 11 stift
   i ett anrop.
3. **Grinda** — PWR_FLAG, sedan ERC till noll.
4. **Gör läsbart och TITTA** — rendera SVG → PNG (cairosvg finns i serverns venv) och läs bilden.
5. **Lämna över** — `annotate_schematic` → `create_board_from_schematic`.

## Fyra observerade begränsningar i den testade versionen

1. ⚠️ **Vissa power-symboler gav ett oläsbart schema.** Se
   [[power-symboler-korrumperar-schemat]]. Använd nätetiketter. `PWR_FLAG` var den enda
   testade medlemmen i `power`-biblioteket som fungerade.
2. ⚠️ **En timeout påverkar exakt nästa anrop.** Efter att `search_symbols` slår i sin
   30-sekundersgräns misslyckas nästa anrop med `Cannot read properties of undefined (reading
   'length')` — även ett anrop som annars fungerar. Anropet därefter går bra. Kön ligger ett
   steg efter för exakt en request. Gör om anropet, felsök inte.
3. ⚠️ **ERC-rent ≠ läsbart.** Första bygget hade noll överträdelser och var oanvändbart:
   etiketter ovanpå referensbeteckningar, och eftersom etikettkoppling inte ritar NÅGRA
   trådar låg delarna utspridda utan synlig koppling. Därför finns planeringsfasen.
4. ⚠️ **`lint_schematic_cosmetic` är inte elektriskt neutral.** Den döljer stiftnamn i den
   CACHADE symboldefinitionen så den inte längre matchar biblioteket → `lib_symbol_mismatch`,
   ERC gick 0 → 1. Kontrollerad jämförelse: samma körning med bara
   `autoplace_schematic_fields` + `suggest_schematic_declutter(apply=True)` stannade på 0.

Övrigt verifierat: `suggest_schematic_declutter` är **torrkörning** om man inte skickar
`apply=True` (den skriver `"applied": false`, lätt att missa) och flyttade överlapp 17 → 13.
Rotation flyttar stift — `Device:LED` vid 270° har katoden UPPÅT, alltså omvänd polaritet
som passerar ERC tyst; kontrollera med `get_schematic_pin_locations` efter rotation.

## Konnect-mönstren krävde översättning

Den utvärderade versionen av `mixelpixx/Konnect` anropar `add_power_symbol`,
`connect_pins`, `batch_connect_to_net` och `search_templates` — **inget av dem finns i den
här servern**. Varje mönster översattes till `batch_add_and_connect` och verifierades.
Idén som bar över var planner/designer-delningen.

## Känd kvarvarande brist

`#FLG`-referenstexten renderas ovanpå sin egen nätetikett och inget kosmetiskt verktyg
fixar det. Skillen säger det rakt ut och ger kringgången (~12 mm fritt utrymme, eller
`set_schematic_property_position`) i stället för att påstå ett rent resultat.

→ [[kicad-mcp-server]] + [[kicad-cli]]
