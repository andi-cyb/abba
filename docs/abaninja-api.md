# AbaNinja-API: Zugriff aus Claude

- **Basis-URL:** `https://api.abaninja.ch/accounts/43815f65-b965-4f8c-847f-b4aac49a0e22/`
- **Account-UUID (cybovate):** `43815f65-b965-4f8c-847f-b4aac49a0e22`. Kein Geheimnis, aber nötig für jeden Aufruf. Es gibt keinen Endpunkt, der sie liefert.
- **Token:** wird in der Cloud-Umgebung «ABBA» automatisch als `Authorization`-Header eingesetzt (siehe `entscheidungen/2026-12-16-abaninja-zugang.md`). Nie ausgeben oder ablegen.
- **Doku:** docs.abaninja.ch ist in der Umgebung «ABBA» gesperrt (nur api.abaninja.ch erlaubt).

## Erprobte Lese-Aufrufe
| Zweck | Aufruf | Hinweis |
|---|---|---|
| Offene Debitorenrechnungen | `GET documents/v2/invoices?limit=400` | Liefert nur offene Rechnungen (Status `sent`); `limit` max. 400 |
| Zahlungen | `GET finances/v2/payments?perPage=1` | |

## Fehlerbilder
- `403 access_denied … given company`: Token gültig, aber falsche Account-UUID.
- `404` auf `/accounts` ohne UUID: normal, es gibt keine Kontoliste.

## Lesetest 16.12.2026
Zugriff aus «ABBA» erfolgreich (HTTP 200). 4 offene Debitorenrechnungen.
