# Testergebnis: QR-Rechnung in CHF und EUR (22.12.2026)

**Freigabe:** Andi, 22.12.2026 (je ein Testentwurf in CHF und EUR). Nichts versendet, nichts verbucht.

**Vorgehen:** Zwei Rechnungsentwürfe über die AbaNinja-API angelegt (I2026105 CHF, I2026106 EUR, je 108.10 inkl. MWST), PDF-Vorschau erzeugt und den QR-Code maschinell ausgelesen.

| Prüfung | CHF | EUR |
|---|---|---|
| Zahlteil mit QR-Code vorhanden | ja | ja |
| QR-IBAN des richtigen UBS-Kontos, Prüfziffer korrekt | ja | ja |
| 27-stellige QR-Referenz, Prüfziffer korrekt | ja | ja |
| Betrag und Währung korrekt | ja | ja |
| Adressen strukturiert | ja | ja |

**Nicht geprüft:** echte Zahlung und automatische Zuordnung des Zahlungseingangs.

**Feststellung:** Mit aktiver QR-IBAN druckt AbaNinja die normale IBAN nicht auf die Rechnung. Für Kunden im Ausland gehören normale IBAN und BIC deshalb in den Rechnungstext.

**Offen:** Andi vergleicht die EUR-QR-IBAN in AbaNinja mit der Mitteilung der UBS und löscht die beiden Entwürfe.
