## Feedback aus Meilenstein 1

## Präskriptives Domänenmodell
![image](https://github.com/mjung2605/Denissov_Jungilligens_Zellmann_GDW_WS2324/assets/92305681/b6352edf-9470-498d-a7d0-7a14726dc82b)

## Anwendungslogik beschreiben
1. Der Benutzer befindet sich auf einer Party und muss sich, um seinen Songwunsch einzureichen, in der Anwendung registrieren ( POST /users)
2. Nach erfolgreicher Registrierung kann der Benutzer die Partyplaylist einsehen (GET /playlists/{playlistid}, GET /playlists/{playlistid}/songs)
3. Der Benutzer besitzt die Möglichkeit Songwünsche in Form einer Abstimmung einzureichen. Dabei sucht der Benutzer nach einem Song mit entsprechendem Titel, Interpreten und Genre und wählt diesen zur Abstimmung hinzu. (POST /playlists/{playlistid}/songs). In dieser Methode wird auf den externen Webservice von Spotify zugegriffen. Der gewünschte Song wird mit einsehbarer Stimmanzahl der Playlist hinzugefügt.
4. Sollte für den gewünschten Song bereits abgestimmt worden sein, so kann der Benutzer mit seiner Wahl eine weitere Stimme hinzufügen (PUT /playlists/{playlistid}/songs/{songid}).
5. Der DJ kann alle eingereichten Songwünsche/Stimmen einsehen und anhanddessen die Reihenfolge der abgespielten Songs bestimmen. Dabei wird vor allem gezielt auf das jeweilige Genre und Energielevel abgezielt, um eine aufeinander abgestimmte Playlist abzuspielen. Für den Fall, dass ein eingereichter Song doch nicht mehr abgespielt werden soll, besteht die Option, diesen Song aus der Playlist zu löschen (DELETE /playlists/{playlistid}/songs/{songid})   

## Warum mit Post und nicht mit Put gearbeitet wurde
Die Methode /playlists/{playlistid}/songs wurde mit POST realisiert, da sie einen neuen Song mit allen seinen Attributen in die Partyplaylist einfügt. Genau für solche Szenarien (Neuer Datensatz, Objekt mit allen seinen Attributen) eignet sich die Verwendung von POST-Operationen. Eine PUT-Operation hingegen eignet sich für Situationen, in denen man von einem bereits bestehenden Datensatz einzelne/wenige Eigenschaften verändert (Stimmanzahl eines Songs verändern, PUT /playlists/{playlistid}/songs/{songid}).


## Deployment und Testing
Die Application wurde von uns mithilfe des Services Heroku deployed. Die URL, unter welcher unsere API erreichbar ist, ist folgende: . Zum testen der API haben wird das Programm Postman genutzt. Die von uns erstellen Test-Request, und die dazugehörigen Environments, sind hier zu finden:

[Postman Tests]()
[DEV Environment]()
[DEPLOYED Environment]()

## Use Case Diagramm


## Arbeitsmatrix
Den ganzen Monat lang haben wir daran gearbeitet, den Service in Node JS zu implementieren und die Artefakte aus Phase 1 zu verbessern (Domänmodel, Anwendungslogik, Rest-Modellierung, Externer Webserver & POC). In dieser Phase haben wir einen Service entwickelt, der den Nutzen für den Benutzer demonstriert. All dies haben wir dank der API-Integration getan. Während dieses ganzen Prozesses trafen wir uns an der Universität (Bibliothek) und während der Feiertage online. Alle Aufgaben wurden in 3 Teilnehmer (je 33% des Gesamtprojekts pro Team) aufgeteilt und jeder hat seine Aufgabe bewältigt.

[package-lock.json]()

[Main.js]()