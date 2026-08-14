# kicad-mcp-server — current state

Uppdaterad 2026-08-07. Fork av `mixelpixx/KiCAD-MCP-Server`, nu
snabbspolad till **upstream/main = `v2.6.0-7-g0dc3ee8`** (541 commits, noll egna commits
förlorade — `2274337` är bevisad förfader). Servern **fungerar i konfigurerade MCP-klienter**:
221 verktyg, full skriv-kapacitet för scheman OCH kort.
Kompletteras av skillen [[kicad-cli]] för det CLI:t klarar men MCP:n inte.

## Kör-status

- KiCad **10.0.5** i ett macOS-appaket.
- `venv/` byggd från KiCads **egen** Python 3.9.13 med `--system-site-packages` —
  enda interpretern som får BÅDE `pcbnew` (SWIG, inte pip-bar) och `kicad-skip`.
  Verifiera alltid med `./venv/bin/python -c "import skip, pcbnew, kipy"`.
- Registrerad med `KICAD_PYTHON=<repo>/venv/bin/python` i MCP-klienternas konfiguration.
- v2.6.0 kräver nu `kicad-python`/`kipy` (IPC-API) — inte längre bortkommenterad.
  Backend väljs via `KICAD_BACKEND` (`ipc` | `swig` | `auto`, default `auto`).
- SWIG-backenden loggar "DEPRECATED … removed in KiCAD 10.0" men fungerar på 10.0.5.

## Tre observerade begränsningar

Se [[kicad-flyttad-app-bryter-venv]], [[jlcpcb-db-ligger-i-application-support]] och
[[power-symboler-korrumperar-schemat]]. I den testade kombinationen server v2.6.0 och
KiCad 10.0.5 kunde resultaten likna saknade data eller ett tomt schema; sidorna beskriver
diagnostik och kringgångar.

## Skills

[[kicad-cli]] (grindar och export) och [[kicad-schematic-skill]] (schemadesign, planner/
designer-delning) kompletterar servern.

## Verktygsgapet mot kicad-cli

v2.6.0 wrappar redan Gerbers, drill, pos, ODB++, IPC-2581/D-356, GenCAD,
STEP/GLB/STL/PLY/BREP/XAO/VRML, PDF/SVG/DXF och BOM — bygg inte om det.
Kvarvarande äkta gap: `--schematic-parity`, `--exit-code-violations`, severity-filtrerad
ERC/DRC, `pcb render` (3D-bild), `pcb export stats`, **`--variant`** (KiCad 10:s
monteringsvarianter, helt frånvarande i MCP:n), `jobset run`, `upgrade`-familjen,
`sym`/`fp export svg`, samt `3dpdf`/`u3d`/`stpz`.

⚠️ Med server v2.6.0 på KiCad 10 avslutar `export_sch_hpgl` med 1 eftersom HPGL-stödet
är borttaget för både `sch` och `pcb`.

## Jämförelse: varför den här och inte de andra

Se `decisions/valde-mixelpixx-framfor-alternativen.md`.

→ [[kicad-cli]]
