# Bewertung AbaNinja-MCP-Server

Stand: 16.12.2026. Nur geprüft, nichts installiert.

## Ausgangslage
- Abacus / DeepCloud bietet **keinen offiziellen** MCP-Server für AbaNinja an.
- Die Claude-Projekt-Threads erreichen die AbaNinja-API bereits direkt (Verbindung über Claude, Schlüssel wird nicht im Chat gesehen). Für die bisherige Arbeit war kein MCP-Server nötig.

## Gefundene Angebote

| Angebot | Art | Bewertung |
|---|---|---|
| [ingeniumdesign/abaninja-mcp](https://github.com/ingeniumdesign/abaninja-mcp) v0.2.0 | Open Source (MIT), läuft lokal | **Bester Kandidat**, siehe unten |
| «AbaNinja MCP by usefulapi» ([glama.ai](https://glama.ai/mcp/connectors/io.usefulapi/abaninja)) | Gehosteter Dienst eines Dritten | Abgelehnt: Token und Finanzdaten laufen über fremde Server |
| DelegAIze ([glama.ai](https://glama.ai/mcp/connectors/io.github.toasternet/delegaize/tools/create_abaninja_customer)) | Gehostete Sammel-Plattform | Abgelehnt: gleicher Grund, zusätzlicher Anbieter |

## ingeniumdesign/abaninja-mcp im Detail
**Positiv**
- Läuft lokal, spricht **nur** mit `api.abaninja.ch` (im Code erzwungen), keine Telemetrie gefunden.
- Standard ist **nur lesen** (`ABANINJA_MODE=read`). Schreiben muss ausdrücklich eingeschaltet werden.
- Auch im Modus `write` gesperrt: löschen, stornieren, versenden, mahnen, Bankverbindungen, Webhooks.
- Klein und überschaubar (rund 770 Zeilen Code, 2 Abhängigkeiten), Tests vorhanden, MIT-Lizenz, Sicherheitsrichtlinie vorhanden.
- Token nur über Umgebungsvariable `ABANINJA_API_TOKEN`.

**Risiken**
- Inoffiziell, **eine einzige Person** pflegt das Projekt (erste Version Oktober 2026). Keine Garantie für Weiterführung.
- AbaNinja kennt **keine reinen Lese-Tokens**. Der Schutz «nur lesen» liegt also im Server, nicht bei AbaNinja.
- Der Autor schreibt selbst: Modus `write` schützt vor Versehen, nicht vor manipulierten Anweisungen in Dokumenten. Sicher ist nur `read`.
- Kein npm-Paket; Installation per `git clone` und Node.js 22 auf dem eigenen Rechner.

## Empfehlung (Vorschlag, Entscheid Andi)
1. **Vorerst keinen MCP-Server installieren** (Standard first, Custom last). Die Projekt-Threads haben den API-Zugang bereits; ein MCP-Server bringt nur etwas, wenn Andi AbaNinja auch in Claude Desktop oder in einem lokalen Claude Code nutzen will.
2. **Falls doch gewünscht:** `ingeniumdesign/abaninja-mcp`, fest auf Version **v0.2.0** (Commit `1f45bfa`), nur im Modus **`read`**, nur projektbezogen über `.mcp.json` (nicht kontoweit), mit einem **eigenen Token** nur für diesen Zweck, der sich jederzeit in AbaNinja löschen lässt. Updates nur nach erneuter Prüfung.
3. **Nie** `write` oder `full` aktivieren. Änderungen in AbaNinja macht Andi selbst oder nach ausdrücklicher Freigabe.
