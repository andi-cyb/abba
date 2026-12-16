# Ziel und Prinzipien

## Zielsetzung
Aufbau einer einfachen, zuverlässigen und wartungsarmen Finanzplattform für cybovate auf Basis von AbaNinja.

## Architekturprinzipien
- Standard first, API second, Custom last.
- Standardfunktionalitäten konsequent bevorzugen.
- Einfache und robuste Schnittstellen verwenden.
- Eigenentwicklungen und Abhängigkeiten minimieren.
- AbaNinja ist das führende Finanzsystem.
- Der Finanzbetrieb muss auch ohne WAVE und n8n funktionieren.
- Keine Abhängigkeiten zu NEXUS.
- Keine automatisierte Zahlungsauslösung.

## Vorgehen
1. Geschäftsanforderungen gemeinsam diskutieren.
2. Bankkonten, Währungen und Buchhaltung korrekt einrichten.
3. Standardfunktionalitäten evaluieren und praktisch testen.
4. Verbleibende funktionale Lücken identifizieren.
5. Einfachste verfügbare Schnittstellen auswählen.
6. Erst danach die technische Architektur entwickeln.

## Migration
- Zistemo ist die primäre Quelle für historische Daten.
- bexio dient lediglich zur Übernahme zusätzlicher oder geänderter Geschäftsdokumente.
- Bestehende WAVE-Workflows sind Referenzmaterial, keine Architekturvorgabe.

## Zusammenarbeit
- Andi: Product Owner und Entscheidungsträger.
- Claude: Requirements Engineering, Architektur und Implementierung.
- ChatGPT: unabhängiger Auditor.

Keine Implementierung oder produktive Änderung ohne ausdrückliche Freigabe.
