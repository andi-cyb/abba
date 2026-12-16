# WAVE – Finance Automation

Privates Projekt-Repository für die Finanzplattform der cybovate AG auf Basis von **AbaNinja**.

## Zweck

- **Projektbezogene Konfiguration:** Plugins und MCP-Schnittstellen (z. B. AbaNinja) werden nur hier aktiviert, nicht kontoweit. So vermischt sich nichts mit anderen Chats.
- **Versionierte Dokumentation:** Anforderungen, Entscheidungen und Buchungsregeln sind nachvollziehbar, auch für den unabhängigen Auditor.

## Inhalt

| Pfad | Inhalt |
|---|---|
| `CLAUDE.md` | Verbindliche Projektprinzipien für Claude |
| `.claude/settings.json` | Projekteinstellungen für Claude Code (noch ohne Plugins) |
| `.mcp.json.example` | Vorlage für die AbaNinja-MCP-Anbindung (ohne Secrets, nur lesend) |
| `docs/mcp-bewertung.md` | Bewertung der AbaNinja-MCP-Server |
| `docs/prinzipien.md` | Ziel, Architekturprinzipien, Rollen |
| `docs/buchungsregeln.md` | Konten, Steuercodes, Buchungsregeln |
| `docs/entscheidungen/` | Entscheidungsprotokoll (ein Dokument pro Entscheidung) |
| `docs/offene-punkte.md` | Offene Fragen und nächste Schritte |

## Sicherheit

- **Keine Secrets im Repository.** API-Schlüssel kommen nur über Umgebungsvariablen (siehe `.mcp.json.example`).
- **Keine Belege, Lohndaten oder personenbezogenen Daten Dritter.** Belege liegen in AbaNinja (Single Source).
- Das Repository bleibt privat.
