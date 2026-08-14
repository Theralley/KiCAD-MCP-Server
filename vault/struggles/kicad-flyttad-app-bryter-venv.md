---
type: gotcha
captured: 2026-08-07
status: fixat
---

# Flyttad KiCad.app kan lämna ett generiskt anslutningsfel

Observerat med MCP-server v2.6.0 och KiCad 10.0.5 på macOS.

## Symptom

`claude mcp list` säger bara `kicad: ✘ Failed to connect — -32000: MCP error -32000:
Connection closed`. Inget mer. Ingen stack, ingen sökväg, inget om Python.

## Riktig orsak

KiCad-appaketet hade flyttats till en ny, nästlad installationsplats. Två referenser blev
inaktuella samtidigt:

1. `venv/bin/python3.9` var en **hängande symlink** till den gamla sökvägen.
2. `KICAD_PYTHON` i user-configen pekade också på den gamla sökvägen.

Servern föll då tillbaka på KiCads medföljande Python, som saknar `kicad-skip`.

Kör servern för hand för att se det riktiga felet — det syns aldrig i klienten:

```
node dist/index.js < /dev/null
→ {"success": false, "message": "Failed to import command handlers",
   "errorDetails": "No module named 'skip'"}
```

## Fix

`pcbnew` är en SWIG-modul som bara finns **inne i** KiCads Python 3.9 och inte går att
pip-installera. `kicad-skip` finns bara på PyPI. Enda interpretern som får båda är ett
venv byggt från KiCads egen python med systempaketen synliga:

```bash
<KiCad.app>/Contents/Frameworks/Python.framework/Versions/3.9/bin/python3 \
  -m venv --system-site-packages venv
./venv/bin/python -m pip install -r requirements.txt
```

Registrera sedan med `KICAD_PYTHON=<repo>/venv/bin/python`.

## Diagnostisera på 5 sekunder nästa gång

```bash
./venv/bin/python -c "import skip, pcbnew, kipy"
```

Att pip-installera i den testade system-Python-versionen löste inte detta eftersom `pcbnew`
distribueras med KiCad.

⚠️ Inaktuella poster kan finnas kvar i flera MCP-klientprofiler. Kontrollera samtliga
konfigurerade profiler.

→ [[kicad-mcp-server]]
