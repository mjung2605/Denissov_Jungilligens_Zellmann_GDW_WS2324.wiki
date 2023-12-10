## Herleitung Projektidee

### Problemszenario
Tim ist in seinem Freundeskreis bekannt dafür, auf privaten Studentenpartys die Musik aufzulegen und für Stimmung zu sorgen. Da die Gäste auf diesen Partys immer unterschiedlich sind und Tim auch nicht alle Präferenzen kennt, fällt es ihm oft schwer abzuschätzen, welche Musik und welches Genre auf der aktuellen Party am besten ankommt. Einzelnen Musikwünschen möchte er gerne nachgehen, aber er kennt die Lieder manchmal nicht und weiß nicht, ob sie zu der aktuellen Stimmung auf der Party passen würden. Tim hätte gerne eine Möglichkeit, eine Übersicht darüber zu bekommen, welche Art von Musik sich von den anwesenden Gästen gewünscht wird. Außerdem wüsste er gerne, ob ein einzelnes gewünschtes Lied zu der aktuellen Musik/Stimmung passt. Die einzelnen Anfragen und die darauffolgende eigene Recherche nehmen viel Zeit in Anspruch, die Tim lieber damit verbringen würde, seine DJ-Skills auf die Probe zu stellen und die Party zu genießen.

### Projektidee
Das Projekt umfasst eine Web-Applikation, die unterstützend auf privaten Partys eingesetzt werden kann, um die Musikwünsche der Gäste zu sammeln und zu sortieren. Gäste können sich hier über einen gängigen Streaming-Dienst einloggen, gewünschte Lieder hinzufügen sowie die anderen bisher eingereichten Lieder sehen und ihre Stimme abgeben. Einreichen bzw. abstimmen kann man außerdem auch (für) einzelne Interpreten. Der Musikverantwortliche der Party (folglich als DJ bezeichnet) bekommt dann eine prozentuale Übersicht über die (meist-)gewünschten Lieder sowie eine generierte Playlist, die die Lieder nach ihrem Energielevel sortiert wiedergibt, um Übergänge zwischen den Liedern möglichst nahtlos zu gestalten. Die statistische Übersicht hat dabei den Sinn, dem DJ und den Nutzern prägnant zu veranschaulichen, welche Musik sich auf der Party am meisten generell gewünscht wird. Sie hat also eine rein informierende Rolle, und zwar die Darstellung von der Auswertung der Stimmen, auf dessen Grundlage die Playlist generiert wird.

Bei z.B. zu wenigen Einreichungen kann die Playlist auch nach Wunsch mit dem Spotify-internen "enhance"-Feature, welches Playlists analysiert und weitere passende Songs hinzufügt, erweitert werden.

Die Anzahl an Stimmen pro Nutzer ist auf eine pro Song/Interpret limitiert, aber es kann für beliebig viele Songs abgestimmt werden. Dies vermeidet Spam-Voting aber ermöglicht den Nutzern dennoch, für alle gewünschten Songs abzustimmen, damit die generierte Playlist die Wünsche möglichst realitätsgetreu darstellt.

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
| /playlists/{playlistid} | `GET` | Gibt eine bestimmte Playlist zurück | JSON | JSON | 200 |
| /playlists/{playlistid} | `DELETE` | Löscht eine bestimmte Playlist |  |  | 204 401 403 |
| /playlists/{playlistid}/songs | `POST` | Fügt einen neuen Song hinzu | JSON | JSON | 201 401 |
| /playlists/{playlistid}/songs | `GET` | Gibt alle Songs zurück |  | JSON | 200 |
| /playlists/{playlistid}/songs/{songid} | `GET` | Gibt einen bestimmten Song zurück | JSON | JSON | 200 404 |
| /playlists/{playlistid}/songs | `DELETE` | Löscht alle Songs der Playlist |  |  | 204 401 404 |
| /playlists/{playlistid}/songs/{songid} | `DELETE` | Löscht einen bestimmten Song aus der Playlist |  |  | 204 401 403 404 |
| /users | `POST` | Fügt einen neuen Nutzer hinzu | JSON | JSON | 201 |
| /users/{userid} | `GET` | Gibt einen bestimmten Nutzer zurück | JSON | JSON | 200 404 |
| /users/{userid}/playlists | `PUT` | Ändert die Rolle eines Nutzers |  |  | 200 401 403 404 |
| /users/{userid} | `DELETE` | Löscht einen bestimmten Nutzer |  |  | 204 401 403 404 |
| /users/{userid}/playlists | `GET` | Zeigt alle Playlists an, an denen der Nutzer teilnimmt |  |  | 200 401 403 404 |

Die Identifikation der Ressourcen fand auf Grundlage des Domänenmodells sowie des Anwendungslogik-Modells statt, wobei die Ressourcen den Entitäten des Modells der Anwendungslogik entsprechen. Es wurden zugriffverweigernde HTTP-Statuscodes (401, 403) hinzugefügt, die unbefugtes Verändern oder Löschen der Playlist/Songs verhindern sollen. So ist es zum Beispiel nur dem Admin erlaubt, die Rolle anderer Nutzer zu ändern oder Songs/Playlists zu löschen. (Die Zuordnung der angemeldeten Nutzer zu den Rollen "admin" und "guest" ist der Modellierung im Domänenmodell zu entnehmen, der "DJ" der Party übernimmt hier die Admin-Rolle).


### Interne Datenstruktur

/playlists