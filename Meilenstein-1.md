## Herleitung Projektidee

### Problemszenario
Tim ist in seinem Freundeskreis bekannt dafür, auf privaten Studentenpartys die Musik aufzulegen und für Stimmung zu sorgen. Da die Musikvorlieben der Partygäste immer unterschiedlich sind und Tim auch nicht alle Präferenzen kennt, fällt es ihm oft schwer abzuschätzen, welche Musik und welches Genre auf der aktuellen Party am besten ankommen würde. Einzelnen Musikwünschen möchte er gerne nachgehen, aber er kennt die Lieder manchmal nicht und weiß nicht, ob sie zu der aktuellen Stimmung auf der Party passen würden. Tim hätte gerne eine Möglichkeit, eine Übersicht darüber zu bekommen, welche Art von Musik sich von den anwesenden Gästen gewünscht wird. Außerdem wüsste er gerne, ob ein einzelnes gewünschtes Lied zu der aktuellen Stimmungslage passt. Die einzelnen Anfragen und die darauffolgende eigene Recherche nehmen viel Zeit in Anspruch, die Tim lieber damit verbringen würde, seine DJ-Skills auf die Probe zu stellen und die Party zu genießen.

### Projektidee
Das Projekt umfasst eine Web-Applikation, die unterstützend auf privaten Partys eingesetzt werden kann, um die Musikwünsche der Gäste zu sammeln und zu sortieren. Gäste können gewünschte Lieder hinzufügen sowie die anderen bisher eingereichten Lieder sehen und ihre Stimme abgeben. Einreichen bzw. abstimmen kann man außerdem auch für einzelne Interpreten. Der Musikverantwortliche der Party (folglich als DJ bezeichnet) bekommt dann eine prozentuale Übersicht über die (meist-)gewünschten Lieder sowie eine generierte Playlist, die die Lieder nach ihrem Genre oder Energielevel sortiert wiedergibt, um Übergänge zwischen den Liedern möglichst nahtlos zu gestalten. Die statistische Übersicht hat dabei den Sinn, dem DJ und den Nutzern prägnant zu veranschaulichen, welche Musik sich auf der Party am meisten gewünscht wird. Sie hat also eine rein informierende Rolle, und zwar die Darstellung von der Auswertung der Stimmen, auf dessen Grundlage die Playlist generiert wird.

Bei z.B. zu wenigen Einreichungen kann die Playlist auch nach Wunsch mit dem Spotify-internen "Enhance"-Feature, welches Playlists analysiert und weitere passende Songs hinzufügt, erweitert werden (Erläuterungen zur Auswahl der Spotify-Web-API finden sich weiter unten).

Die Anzahl an Stimmen pro Nutzer ist auf eine pro Song/Interpret limitiert, aber es kann für beliebig viele Songs abgestimmt werden. Dies vermeidet Spam-Voting, aber ermöglicht den Nutzern dennoch, für alle gewünschten Songs abzustimmen, damit die generierte Playlist die Wünsche möglichst realitätsgetreu darstellt.

Die Auswertung, aus der eine Playlist generiert wird, findet Song-basiert statt. Wird sich aber ein Interpret gewünscht, also etwas, was nicht direkt als Item der Playlist hinzufügbar ist, muss die Stimme entsprechend interpretiert und ggf. transferiert werden. In einem solchen Fall gibt es verschiedene Szenarien, die auftreten können:

1: Gast 1 reicht Interpret XY als Wunsch ein. Gast 2 wünscht sich ein bestimmtes Lied von Interpret XY. 
Lösung: Das von Gast 1 gewünschte Lied erhält durch diese Übereinstimmung eine weitere Stimme.

2: Gast 1 wünscht sich einen bestimmten Interpreten. Es ist bisher noch kein Song von diesem Interpreten eingereicht worden. 
Lösung: Der aktuelle Top-Song des Interpreten wird herausgesucht, eingereicht und erhält eine Stimme. 

Auch kann es zu einer doppelten Einreichung kommen. Deswegen wollen wir einen Mechanismus implementieren, der überprüft, ob ein gewünschtes Lied schon eingereicht wurde, und falls ja, diesem entsprechend eine Stimme hinzufügen.

Mit diesen Überlegungen sollen Redundanzen und unverwertbare Datensätze vermieden sowie dem DJ die Arbeit des Sortierens abgenommen werden. Die beschriebene "Zusammenfassung" einiger Stimmen unterstützt die Bündelung der Vorlieben der Gäste.

## Erfordernisse unserer Stakeholder

Partygast:

- unkompliziertes Hinzufügen gewünschter Songs

- gute Abstimmung der Musik, sprich keine großen oder unerwarteten Genresprünge

- benutzerfreundliches Interface zur Stimmabgabe

- Übersicht über (Anzahl) bereits eingereichter Songwünsche


DJ:

- Übersicht über bereits eingereichte Vorschläge und deren Anzahl

- Vorschläge zu passenden Genre-Blendings (Übergängen)

- Auswertung über (meist)gewünschte Vorschläge

- Möglichkeit aus eingereichten Vorschlägen und Übergangsmöglichkeiten eine Partyplaylist zu erstellen



### Anforderungsermittlung
Um unseren Lösungsansatz und die folgende Konzeption der Anwendung möglichst nutzerfreundlich und effizient gestalten zu können, haben wir einen genaueren Blick auf die Anforderungen an das System geworfen.

Das System muss ein unkompliziertes Hinzufügen gewünschter Songs in die Partyplaylist ermöglichen.

Das System muss Songs nach Genres sortieren und dem DJ logische Zusammenstellungen vorschlagen können.

Das System muss eine Übersicht über bereits abgegebene Musikvorschläge für alle Partygäste + DJ ersichtlich machen.

Das System muss Benutzerfreundlichkeit und User Experience (UX) priorisieren.

## Domänenmodell

![image](https://github.com/mjung2605/Denissov_Jungilligens_Zellmann_GDW_WS2324/assets/92305681/75284d81-5aa8-4ed4-9f9c-d92a44a85a2e)

## Anwendungslogik

![image](https://github.com/mjung2605/Denissov_Jungilligens_Zellmann_GDW_WS2324/assets/92305681/b3270473-ccf7-46b8-8a01-5faa23048642)

## Konzeption der REST-Schnittstelle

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
| /playlists/{playlistid}/songs/{songid} | `PUT` | Ändert Songdaten (hier: Stimmanzahl) | JSON |  | 204 401 404 |
| /playlists/{playlistid}/songs | `DELETE` | Löscht alle Songs der Playlist |  |  | 204 401 404 |
| /playlists/{playlistid}/songs/{songid} | `DELETE` | Löscht einen bestimmten Song aus der Playlist |  |  | 204 401 403 404 |
| /users | `POST` | Fügt einen neuen Nutzer hinzu | JSON | JSON | 201 |
| /users/{userid} | `GET` | Gibt einen bestimmten Nutzer zurück |  | JSON | 200 404 |
| /users/{userid} | `DELETE` | Löscht einen bestimmten Nutzer |  |  | 204 401 403 404 |
| /users/{userid}/playlists | `GET` | Zeigt alle Playlists an, an denen der Nutzer teilnimmt |  | JSON | 200 401 403 404 |

Die Identifikation der Ressourcen fand auf Grundlage des Domänenmodells sowie des Anwendungslogik-Modells statt, wobei die Ressourcen den Entitäten des Modells der Anwendungslogik entsprechen. Es wurden zugriffverweigernde HTTP-Statuscodes (401, 403) hinzugefügt, die unbefugtes Verändern oder Löschen der Playlist/Songs verhindern sollen. So ist es zum Beispiel nur dem Admin einer Playlist erlaubt, die Playlist oder Songs zu löschen. 
Was in dieser Struktur natürlich noch fehlt, ist die Spotify-Authentifikation. Hier nehmen wir im folgenden Abschnitt "Interne Datenstruktur" an, dass sich ein Nutzer darüber angemeldet hat (und Admin einer Playlist ist) und so alle Requests erfolgreich verlaufen.


### Interne Datenstruktur

Die genauere Datenstruktur von Requests und Responses haben wir hier mit Beispieldaten veranschaulicht. Die interne Strukturierung leitet sich aus unserem Anwendungslogik-Modell mit sowohl den Attributen der Entitäten als auch deren Beziehungen untereinander. 

( Hier fand eine kleine Iteration der obigen Anwendungslogik statt: Wir haben uns entschieden, davon abzusehen, den Nutzern die Eigenschaft "Rolle" (DJ/Host oder Gast) zu geben, da dies sich ja von Playlist zu Playlist unterscheiden kann und viel Datenspeicher-Aufwand (mit zusätzlichen Beziehungen etc.) mit sich bringen würde. Stattdessen speichern wir einfach den Nutzernamen des Erstellers als Eigenschaft von einer Playlist ("`admin`") ab. Somit reicht ein einfacher Namensabgleich, falls ein Nutzer die Playlist z.B. löschen möchte, um zu prüfen, ob er dazu berechtigt ist (denn die Playlist löschen können soll nur der Admin/Ersteller). )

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
## Einbindung Externer Web Service

### Auswahl des Web-Services

Für unseren extern einzubindenden Web-Service kamen Musik-Streaming-Plattformen in Frage, die möglichst gängig sind/eine hohe Nutzerzahl haben (um für Familiarität zu sorgen und die Wahrscheinlichkeit zu erhöhen, dass die Partygäste auf der besagten Streaming-Anwendung schon registriert sind und sich somit unkompliziert über diesen Account anmelden zu können), eine große Bandbreite an verfügbaren Songs aufweisen und die von uns benötigten Features in ihrer Web-API anbieten. Schaut man sich die großen Streaming-Services an, liegt Spotify weit vorne[1]. Der Vorteil bei Spotify ist außerdem die Plattformunabhängigkeit, die bei Spotifys größten Konkurrenten Apple Musik nicht gegeben ist. Die Web-API (https://developer.spotify.com/documentation/web-api) bietet eine Vielzahl von Features an, unter anderem für das Erstellen und Bearbeiten von Playlists, empfohlene Songs basiert auf schon hinzugefügten Songs sowie die Analyse der Audio-Features eines Tracks (z.B. energy, instrumentalness, liveness, valence, ...; Wir versuchen uns hier auf eine geringe Anzahl an Parametern zu konzentrieren. In der obigen Modellierung wurde nur der "energy"-Parameter [2] berücksichtigt.). Aufgrund dieser Vielfältigkeit an Nutzungsmöglichkeiten fiel unsere Entscheidung schnell auf die Spotify Web-API.

[1] https://www.businessofapps.com/data/music-streaming-market/ (zuletzt abgerufen am 11.12.2023)

[2] https://developer.spotify.com/documentation/web-api/reference/get-audio-features (zuletzt abgerufen am 11.12.2023)

### Proof Of Concept

![image](https://github.com/mjung2605/Denissov_Jungilligens_Zellmann_GDW_WS2324/assets/92305681/3d85230d-e57a-4088-9d32-651d33b312cb)

Leider lässt sich die benötigte Bibliothek "com.adamratzman:spotify-api-kotlin-core:3.8.8" nicht einbinden, welche essenziell für die Verbindung zur Spotify-Web-API ist. Dadurch war leider auch keine Ausführung des PoCs möglich. Es wird noch nach Lösungen gesucht, diese Bibliothek nachträglich einzubinden.
https://github.com/mjung2605/Denissov_Jungilligens_Zellmann_GDW_WS2324/blob/main/PocController.kt

UPDATE 14.12.2023: PoC konnte erfolgreich durchgeführt werden. https://github.com/mjung2605/Denissov_Jungilligens_Zellmann_GDW_WS2324/blob/main/DJManager/src/main/kotlin/de/thkoeln/gm/djmanager/spotifyauths/SpotifyRestController.kt

## Arbeitsmatrix

| Aufgabe | Arthur | Alex | Meike |
|---|---|---|---|
| Problemszenario | 33% | 33% | 33% |
| Projektidee | 33% | 33% | 33% |
| Stakeholder | 40% | 40% | 20% |
| Anforderungen | 45% | 45% | 10% |
| Domänenmodell | 30% | 30% | 40% |
| Anwendungslogik | 20% | 20% | 60% |
| REST-Konzeption | 15% | 15% | 70% |
| Auswahl des Web-Services | 33% | 33% | 33% |
| Proof Of Concept | 45% | 45% | 10% |
| Proof Of Concept revision | 0% | 0% | 100% |