## Herleitung Projektidee

### Problemszenario
Tim ist in seinem Freundeskreis bekannt dafür, auf privaten Studentenpartys die Musik aufzulegen und für Stimmung zu sorgen. Da die Gäste auf diesen Partys immer unterschiedlich sind und Tim auch nicht alle Präferenzen kennt, fällt es ihm oft schwer abzuschätzen, welche Musik und welches Genre auf der aktuellen Party am besten ankommt. Einzelnen Musikwünschen möchte er gerne nachgehen, aber er kennt die Lieder manchmal nicht und weiß nicht, ob sie zu der aktuellen Stimmung auf der Party passen würden. Tim hätte gerne eine Möglichkeit, eine Übersicht darüber zu bekommen, welche Art von Musik sich von den anwesenden Gästen gewünscht wird. Außerdem wüsste er gerne, ob ein einzelnes gewünschtes Lied zu der aktuellen Musik/Stimmung passt. Die einzelnen Anfragen und die darauffolgende eigene Recherche nehmen viel Zeit in Anspruch, die Tim lieber damit verbringen würde, seine DJ-Skills auf die Probe zu stellen und die Party zu genießen.

### Projektidee
Das Projekt umfasst eine Web-Applikation, die unterstützend auf privaten Partys eingesetzt werden kann, um die Musikwünsche der Gäste zu sammeln und zu sortieren. Gäste können sich hier über einen gängigen Streaming-Dienst einloggen, gewünschte Lieder hinzufügen sowie die anderen bisher eingereichten Lieder sehen und ihre Stimme abgeben. Einreichen bzw. abstimmen kann man außerdem auch (für) einzelne Interpreten. Der Musikverantwortliche der Party (folglich als DJ bezeichnet) bekommt dann eine prozentuale Übersicht über die (meist-)gewünschten Lieder sowie eine generierte Playlist, die die Lieder nach ihrem Energielevel sortiert wiedergibt, um Übergänge zwischen den Liedern möglichst nahtlos zu gestalten. Die statistische Übersicht hat dabei den Sinn, dem DJ und den Nutzern prägnant zu veranschaulichen, welche Musik sich auf der Party am meisten generell gewünscht wird. Sie hat also eine rein informierende Rolle, und zwar die Darstellung von der Auswertung der Stimmen, auf dessen Grundlage die Playlist generiert wird.

Bei z.B. zu wenigen Einreichungen kann die Playlist auch nach Wunsch mit dem Spotify-internen "enhance"-Feature, welches Playlists analysiert und weitere passende Songs hinzufügt, erweitert werden.

Die Anzahl an Stimmen pro Nutzer ist auf eine pro Song/Interpret limitiert, aber es kann für beliebig viele Songs abgestimmt werden. Dies vermeidet Spam-Voting, aber ermöglicht den Nutzern dennoch, für alle gewünschten Songs abzustimmen, damit die generierte Playlist die Wünsche möglichst realitätsgetreu darstellt.

Die Auswertung, aus der eine Playlist generiert wird, findet Song-basiert statt. Wird sich aber ein Interpret gewünscht, also etwas, was nicht direkt als Item der Playlist hinzufügbar ist, muss die Stimme entsprechend interpretiert und ggf. transferiert werden. In einem solchen Fall gibt es verschiedene Szenarien, die auftreten können:

1: Gast 1 reicht Interpret XY als Wunsch ein. Gast 2 wünscht sich ein bestimmtes Lied von Interpret XY. 
Lösung: Das von Gast 1 gewünschte Lied erhält durch diese Übereinstimmung eine weitere Stimme.

2: Gast 1 wünscht sich einen bestimmten Interpreten. Es ist bisher noch kein Song von diesem Interpreten eingereicht worden. 
Lösung: Der aktuelle Top-Song des Interpreten wird herausgesucht und eingereicht und erhält eine Stimme. 

Auch kann es zu einer doppelten Einreichung kommen. Deswegen wollen wir einen Mechanismus implementieren, der überprüft, ob ein gewünschtes Lied schon eingereicht wurde, und falls ja, diesem entsprechend eine Stimme hinzufügen.

Mit diesen Überlegungen sollen Redundanzen und unverwertbare Datensätze vermieden sowie dem DJ die Arbeit des Sortierens abgenommen werden. Die beschriebene "Zusammenfassung" einiger Stimmen unterstützt die Bündelung der Vorlieben der Gäste.

## Erfordernisse unserer Stakeholder

Partygast fordert:

- unkompliziertes Hinzufügen gewünschter Songs

- gute Abstimmung der Musik, sprich keine großen oder unerwarteten Genresprünge

- benutzerfreundliches Interface zur Stimmabgabe

- Übersicht über (Anzahl) bereits eingereichter Songwünsche


DJ fordert:

- Übersicht über bereits eingereichte Vorschläge und deren Anzahl

- Vorschläge zu passenden Genre-Blendings (Übergängen)

- Auswertung über (meist)gewünschte Vorschläge

- Möglichkeit aus eingereichten Vorschlägen und Übergangsmöglichkeiten eine Partyplaylist zu erstellen



### Anforderungsermittlung
Um unseren Lösungsansatz und die folgende Konzeption der Anwendung möglichst nutzerfreundlich und effizient gestalten zu können, haben wir einen genaueren Blick auf die Anforderungsermittlung geworfen.

Das System muss ein unkompliziertes Hinzufügen gewünschter Songs in die Partyplaylist ermöglichen.

Das System muss Songs nach Genres sortieren und dem DJ logische Zusammenstellungen vorschlagen können.

Das System muss eine Übersicht über bereits abgegebene Musikvorschläge für alle Partygäste und DJ ersichtlich machen.

Das System muss Benutzerfreundlichkeit und User Experience (UX) priorisieren.

## Domänenmodell

## Anwendungslogik

## Konzeption der REST-Schnittstelle

### Auswahl der API

### Statuscodes

Erklärung der allgemeinen Statuscodes:

400: Request hat Syntaxfehler

500: Interner Serverfehler

501: Methode nicht implementiert

...

Erklärung der spezifischen Statuscodes (abweichend je nach Anfrage/Ressource -> siehe Ressourcen-Konzeption):

200: Erfolgreiche Request, Ergebnis in Response

201: Erfolgreiche Request, Ressource erstellt

204: Erfolgreiche Request, aber Response ohne Content

401: Ein nicht authentifizierter Nutzer darf diese Anfrage nicht durchführen

403: (Authentifizierter) Benutzer hat keine Berechtigung, diese Request durchzuführen

404: Ressource nicht gefunden


### Ressourcen-Konzeption


| Ressource | HTTP-Verb | Beschreibung | Content Type Request | Content Type Response | Statuscode |
| --- | --- | --- | --- | --- | --- |
| /playlists | `POST` | Erstellt eine neue Playlist | JSON | JSON | 201 401 |
| /playlists/{playlistid} | `GET` | Gibt eine bestimmte Playlist zurück |  | JSON | 200 |
| /playlists/{playlistid} | `DELETE` | Löscht eine bestimmte Playlist |  |  | 204 401 403 |
| /playlists/{playlistid}/songs | `POST` | Fügt einen neuen Song hinzu | JSON | JSON | 201 401 |
| /playlists/{playlistid}/songs | `GET` | Gibt alle Songs zurück |  | JSON | 200 |
| /playlists/{playlistid}/songs/{songid} | `GET` | Gibt einen bestimmten Song zurück | JSON | JSON | 200 404 |
| /playlists/{playlistid}/songs | `DELETE` | Löscht alle Songs der Playlist |  |  | 204 401 404 |
| /playlists/{playlistid}/songs/{songid} | `DELETE` | Löscht einen bestimmten Song aus der Playlist |  |  | 204 401 403 404 |
| /users | `POST` | Fügt einen neuen Nutzer hinzu | JSON | JSON | 201 |
| /users/{userid} | `GET` | Gibt einen bestimmten Nutzer zurück |  | JSON | 200 404 |
| /users/{userid} | `DELETE` | Löscht einen bestimmten Nutzer |  |  | 204 401 403 404 |
| /users/{userid}/playlists | `GET` | Zeigt alle Playlists an, an denen der Nutzer teilnimmt |  | JSON | 200 401 403 404 |

Die Identifikation der Ressourcen fand auf Grundlage des Domänenmodells sowie des Anwendungslogik-Modells statt, wobei die Ressourcen den Entitäten des Modells der Anwendungslogik entsprechen. Es wurden zugriffverweigernde HTTP-Statuscodes (401, 403) hinzugefügt, die unbefugtes Verändern oder Löschen der Playlist/Songs verhindern sollen. So ist es zum Beispiel nur dem Admin einer Playlist erlaubt, die Playlist oder Songs zu löschen. 
Was in dieser Struktur natürlich noch fehlt, ist die Spotify-Authentifikation. Hier nehmen wir im folgenden Abschnitt "Interne Datenstruktur" an, dass sich ein Nutzer darüber angemeldet hat (und Admin einer Playlist ist) und so alle Requests erfolgreich verlaufen.


### Interne Datenstruktur

Die interne Datenstruktur in Form von 

/playlists `POST`
```
// Request
{
"partyLoc": "Am Sandberg 1"
"partyDate": "26.01.2024"
"partyTime": "19:00 Uhr"
}

// Response
{
"id": "000003e8-97a5-21ee-9900-325096b39f47"
"partyLoc": "Am Sandberg 1"
"partyDate": "26.01.2024"
"partyTime": "19:00 Uhr"
"admin": "justmeike"
"songs": [  ]
"users": 
  [
    {
    "id": 
    "username": "justmeike"
    }
  ]
}
```

/playlists/{playlistid} `GET` 
```
// Response
{
"id": "000003e8-97a5-21ee-9900-325096b39f47"
"partyLoc": "Am Sandberg 1"
"partyDate": "26.01.2024"
"partyTime": "19:00 Uhr"
"admin": "justmeike"
"songs": [  ]
"users": 
  [
    {
    "id": 
    "username": "justmeike"
    }
  ]
}
```

/playlists/{playlistid}/songs `POST` 
```
// Request
{
"name": "Water"
"artist": "Tyla"
}
// Response
{
"id": "2a2d5702-477d-4bb8-8f4b-8622195ada99"
"name": "Water"
"artist": "Tyla"
"energylvl": "7.8"
"votes": "1"
"addedBy": "justmeike"
"playlistid": "000003e8-97a5-21ee-9900-325096b39f47"
}
```

/playlists/{playlistid}/songs `GET` 
```
// Response
{
"id": "2a2d5702-477d-4bb8-8f4b-8622195ada99"
"name": "Water"
"artist": "Tyla"
"energylvl": "6.1"
"votes": "1"
"addedBy": "justmeike"
"playlistid": "000003e8-97a5-21ee-9900-325096b39f47"
}, 
{
"id": "331298eb-c8c0-442b-b84b-e1476cc7e8a8"
"name": "greedy"
"artist": "Tate McRae"
"energylvl": "7.0"
"votes": "2"
"addedBy": "justmeike"
"playlistid": "000003e8-97a5-21ee-9900-325096b39f47"
}, ...
```

/playlists/{playlistid}/songs/{songid} `GET` 
```
// Response
{
"id": "2a2d5702-477d-4bb8-8f4b-8622195ada99"
"name": "Water"
"artist": "Tyla"
"energylvl": "6.1"
"votes": "1"
"addedBy": "justmeike"
"playlistid": "000003e8-97a5-21ee-9900-325096b39f47"
} 
```

/users `POST`
```
// Request
{
"username": "idlehann"
}

// Response
{
"id": "be10daa7-496f-423b-8e46-8241f1291eff"
"username": "idlehann"
"playlists": [  ]
}
```

/users/{userid} `GET`
```
// Response
{
"id": "be10daa7-496f-423b-8e46-8241f1291eff"
"username": "idlehann"
"playlists": [  ]
}
```

/users/{userid}/playlists `GET`
```
// Response
{
"id": "000003e8-97a5-21ee-9900-325096b39f47"
"partyLoc": "Am Sandberg 1"
"partyDate": "26.01.2024"
"partyTime": "19:00 Uhr"
"admin": "justmeike"
"songs": 
  [
    {
    "id": "2a2d5702-477d-4bb8-8f4b-8622195ada99"
    "name": "Water"
    "artist": "Tyla"
    "energylvl": "6.1"
    "votes": "1"
    "addedBy": "justmeike"
    }
  ]
"users": 
  [
    { 
    "id": "5710eccc-2dcc-4e0a-a150-4f199da01ae2"
    "username": "justmeike"
    },
    { 
    "id": "be10daa7-496f-423b-8e46-8241f1291eff"
    "username": "idlehann"
    },
    { 
    "id": "8257311a-649b-45e5-a7d9-d7dfa8ae8d31"
    "username": "sapphicsvt"
    }
  ]
},  
{
"id": "8d7c6fb6-8859-48f2-9b7b-c8691d8d796e"
"partyLoc": "Steinmüllerallee 3"
"partyDate": "03.03.2024"
"partyTime": "14:00 Uhr"
"admin": "sapphicsvt"
"songs":
  [
    {
    "id": "94153c1f-ecae-41b8-b3e6-e5599acb7d39"
    "name": "Water"
    "artist": "Tyla"
    "energylvl": "6.1"
    "votes": "1"
    "addedBy": "justmeike"
    }, 
    {
    "id": "331298eb-c8c0-442b-b84b-e1476cc7e8a8"
    "name": "greedy"
    "artist": "Tate McRae"
    "energylvl": "7.0"
    "votes": "2"
    "addedBy": "justmeike"
    }
  ]
"users": 
  [
    { 
    "id": "8257311a-649b-45e5-a7d9-d7dfa8ae8d31"
    "username": "sapphicsvt"
    },
    { 
    "id": "5710eccc-2dcc-4e0a-a150-4f199da01ae2"
    "username": "justmeike"
    }
  ]
}
```
## Proof of Concept

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-dbc597b4-7fff-9722-41ff-d3a18b4f8182"><h2 dir="ltr" style="line-height:1.5;background-color:#ffffff;margin-top:18pt;margin-bottom:12pt;padding:0pt 0pt 5.1pt 0pt;"><span style="font-size:10.5pt;font-family:Arial,sans-serif;color:#161616;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Proof-of-Concept</span></h2><div dir="ltr" style="margin-left:0pt;" align="left">
Beschreibung | Exit-Kriterien | Fall-Kriterien | Fallbacks
-- | -- | -- | --
Verbindung zu Spotify Web API muss hergestellt werden | Spotify Web API ist über einen Endpunkt erreichbar | Es kann keine Verbindung zur Spotify Web API hergestellt werden | Eine API eines anderen Musik-Streaming-Dienstes muss getestet werden
Möglichkeit Daten von Spotify abzurufen (Songnamen, Alben, Interpreten und Genres) | System greift auf Daten von Spotify zu, indem es auf Spotify nach angeforderten Items sucht | Trotz Zugriff auf Spotify Web API werden nicht die gewünschten Items zurückgeliefert | Da Möglichkeit von Spotify angeboten wird, auf Syntaxfehler prüfen
Suchfunktion für oben genannte Aspekte | System erhält Daten zu geforderten Suchkriterien | Dem System können entweder keine oder nur unbrauchbare Daten zurückgeliefert werden | Überprüfung, ob Suchparameter ( Bsp. q und type) korrekt gesetzt wurden

</div></b><!--EndFragment-->
</body>
</html>
