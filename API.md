## API

Per POST-Request an die api.php können Nachrichten erstellt und gelesen werden.
Dazu muss als Payload ein JSON-Objekt übergeben werden.

### Nachricht erstellen

__Request:__

```json
  {
    "action": "create",
    "message": "hello world",
    "mail": "someone@gmail.com"}
  }
```

  * "action" muss "create" sein.
  * "message" enthält die zu verschlüsselnde Nachricht.
  * "mail" ist die Mailadresse, die über Erstellung und Abholung der Nachricht informiert wird (optional)
  * Beispiel mit curl:

```bash
curl -X POST \
  http://khannover.mooo.com/min/api.php \
  -H 'Content-Type: application/json' \
  -d '{"action": "create","message": "hello world","mail": "someone@gmail.com"}'
```

__Response:__

```json
{
    "link": "http://khannover.mooo.com/min/index.php?id=uJ1K3heMtQzkoI5P6SyGcdfm4DA7lBHqLawFXE2irR0v8WCg9b.txt&password=EUiPkN3x9HRTLZFMu7BaWAmjOVYw5hSd",
    "id": "uJ1K3heMtQzkoI5P6SyGcdfm4DA7lBHqLawFXE2irR0v8WCg9b",
    "password": "EUiPkN3x9HRTLZFMu7BaWAmjOVYw5hSd",
    "status": "success",
    "mailstatus": "sent to someone@gmail.com",
    "mail": "someone@gmail.com",
    "date": "20180301 22:50:33"
}
```

  * "link" enthält einen Link, der im Browser geöffnet werden kann und der die Nachricht entschlüsselt als HTML-Seite anzeigt.
  * "id" ist die ID der neu erstellten Nachricht
  * "password" ist das Passwort, welches zum Entschlüsseln der Nachricht benötigt wird
  * "status" zeigt, ob die Nachricht erfolgreich angelegt wurde
  * "mailstatus" zeigt, ob eine Mail über die Erstellung der Nachricht erfolgreich versendet wurde
  * "mail" ist die Mailadresse, die beim Erstellen der Nachricht angegeben wurde
  * "date" ist das Datum und die Zeit der Verarbeitung
  
### Nachricht abholen

__Request:__

```json 
{
  "action": "get",
  "id": "yxCIRf132wh9JlP8vmVNOoTcQuBUEa5KWAe-X7gjrGFzp4LHDt",
  "password": "idXZNeSm6bzsp1Ilr9Ukn2JKRyCghPTW"
}
```

  * "action" muss "get" sein
  * "id" ist die ID der abzuholenden Nachricht
  * "password" ist das Password, welches beim Erstellen der Nachricht generiert wurde
  * Beispiel mit curl:
```bash
curl -X POST \
  http://khannover.mooo.com/min/api.php \
  -H 'Content-Type: application/json' \
  -d '{"action": "get","id": "yxCIRf132wh9JlP8vmVNOoTcQuBUEa5KWAe-X7gjrGFzp4LHDt","password": "idXZNeSm6bzsp1Ilr9Ukn2JKRyCghPTW"}'
```  
  
__Response:__

```json
{
    "status": "success",
    "message": "hello world",
    "id": "yxCIRf132wh9JlP8vmVNOoTcQuBUEa5KWAe-X7gjrGFzp4LHDt",
    "date": "20180301 22:51:03"
}
```

  * "status" zeigt ob der Request erfolgreich angenommen wurde
  * "message" ist die entschlüsselte Nachricht
  * "id" ist die ID der Nachricht, die entschlüsselt wurde
  * "date" ist der Zeitpunkt der Abholung