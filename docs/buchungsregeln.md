# Buchungsregeln (AbaNinja)

Stand: 16.12.2026. Quelle: Entscheidungen von Andi im Projekt.

## Konten
| Konto | Verwendung |
|---|---|
| 1090 | Geldtransfer / Kontoüberträge |
| 2141 | Kontokorrent Andi |
| 2270 | BVG |
| 2271 | AHV |
| 2272 | AXA UVG/KTG |
| 5600 | Löhne, inkl. Quellensteuer (Kanton Aargau) |
| 5900 | Fremdleistungen (externe Mitarbeitende) |
| 6520 | Gebühren |

## Steuercodes
- **«–» = «Irrelevant» (0 %)**: für Umbuchungen und Exportrechnungen.
- **«Bezugssteuer» 8.1 %**: siehe unten.

## Bezugsteuer
- Einmal **am Jahresende** als Journalbuchung mit Steuersatz «Bezugssteuer» 8.1 %, nicht quartalsweise.
- Berechnung für 2026: am 05.01.2027.
- MWST-Abrechnung erst im Februar.

## Journalbuchungen und Belege
- Andi erfasst Journalbuchungen selbst (die API bietet dafür keine Funktion).
- AbaNinja erlaubt **nur einen Anhang pro Buchung** → mehrere Belege zu einem PDF zusammenfassen.
- Vor jeder Buchungsliste den aktuellen Journal-Export von Andi abgleichen (die API liefert das Journal nicht).

## Lieferantenrechnungen und Zahlungen
- Die API kann keine Lieferantenrechnungen anlegen.
- Andi zahlt Rechnungen selbst per QR in der UBS-App, immer zum Fälligkeitsdatum. **Keine automatisierte Zahlungsauslösung.**
- AbaNinja kennt keine Lieferantenbestellungen. Adressen sind Kunde und Lieferant zugleich. Bestellnummern-Format: `P2026xxx`.

## Spesen
- Belege **unter CHF 50**: immer bei Andi nachfragen, er darf diese nicht als Spesen absetzen.
- Stornierte Belege: mit **0.00** aufnehmen, wenn das Storno auf der Rechnung steht, sonst mit dem Originalbetrag.

## Löhne
- Lohnabrechnung per Excel vom Treuhänder; Meldungen macht cybovate direkt.
- **Kein Lohnmodul** in AbaNinja, nur die Verbuchung.

## Single Source
- Verträge, Rechnungen und Belege nur in AbaNinja erfassen. Andere Systeme (z. B. Pipedrive) höchstens mit Link auf das AbaNinja-Dokument.
