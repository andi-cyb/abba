# AbaNinja-Zugang: direkte API, Token projektgebunden

- **Kontext:** Claude greift in den Projekt-Threads direkt auf die AbaNinja-API zu. Der Token lag in der Standard-Umgebung von Claude und galt damit für alle Sitzungen.
- **Entscheidung:** Kein MCP-Server (siehe `../mcp-bewertung.md`). Der Token liegt als «Network secret» in der eigenen Claude-Cloud-Umgebung **«WAVE (ABBA)»**, die nur `api.abaninja.ch` erreicht und mit diesem Repository verknüpft ist. Aus der Standard-Umgebung wird er entfernt.
- **Nie:** Token im Repository, in `.env`-Dateien im Repo, in GitHub-Secrets oder im Chat.
- **Begründung:** Wie bisher (Standard first), aber ohne Vermischung mit anderen Projekten. Claude sieht den Token nie, er wird erst beim Aufruf von api.abaninja.ch eingesetzt.
- **Entschieden von:** Andi, 16.12.2026
