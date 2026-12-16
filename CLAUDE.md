# CLAUDE.md – WAVE – Finance Automation

Diese Regeln gelten für jede Arbeit in diesem Repository. Sprache: Deutsch (Schweizer Schreibweise, «ss»). Andi ist Product Owner und kein Entwickler: kurz, klar, ohne Fachjargon antworten.

## Rollen
- **Andi:** Product Owner und Entscheidungsträger.
- **Claude:** Requirements Engineering, Architektur, Implementierung.
- **ChatGPT:** unabhängiger Auditor.

## Architekturprinzipien
1. **Standard first, API second, Custom last.** Standardfunktionen von AbaNinja konsequent bevorzugen.
2. **AbaNinja ist das führende Finanzsystem** und die einzige Quelle für Verträge, Rechnungen und Belege (Single Source). Andere Systeme (z. B. Pipedrive) höchstens mit Link auf das AbaNinja-Dokument.
3. Einfache, robuste Schnittstellen; Eigenentwicklungen und Abhängigkeiten minimieren.
4. Der Finanzbetrieb muss **auch ohne WAVE und n8n** funktionieren.
5. **Keine Abhängigkeiten zu NEXUS.**
6. **Keine automatisierte Zahlungsauslösung.** Andi zahlt selbst (QR in der UBS-App, zum Fälligkeitsdatum).

## Arbeitsregeln
- **Keine Implementierung und keine produktive Änderung ohne ausdrückliche Freigabe von Andi.** Das gilt auch für Schreibzugriffe über die AbaNinja-API.
- Anforderungen kritisch hinterfragen und einfachere Alternativen vorschlagen.
- Anforderungen, Annahmen, offene Fragen, Testergebnisse und Entscheidungen in `docs/` nachvollziehbar dokumentieren. Neue Entscheidung = neue Datei in `docs/entscheidungen/`.
- Vor jeder Buchungsliste den aktuellen Journal-Export von Andi abgleichen (die API liefert das Journal nicht).
- Buchungsregeln: siehe `docs/buchungsregeln.md`.
- AbaNinja-API (Basis-URL, Account-UUID, erprobte Aufrufe): siehe `docs/abaninja-api.md`.

## Daten und Sicherheit
- **Niemals Secrets committen.** API-Schlüssel nur über Umgebungsvariablen. `.mcp.json` und `.env` sind in `.gitignore`.
- Keine Belege, Lohnabrechnungen, Bankdaten oder personenbezogenen Daten Dritter ins Repository.
- Keine internen Zusagen oder Korrespondenz von Geschäftspartnern zitieren oder ablegen.
