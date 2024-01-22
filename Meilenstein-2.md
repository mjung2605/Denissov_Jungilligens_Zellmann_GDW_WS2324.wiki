## Deployment und Testing
Die Application wurde von uns mithilfe des Services Heroku deployed. Die URL, unter welcher unsere API erreichbar ist, ist folgende: https://gdw2122-mgh.herokuapp.com. Zum testen der API haben wird das Programm Postman genutzt. Die von uns erstellen Test-Request, und die dazugehörigen Environments, sind hier zu finden:

[Postman Tests](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/testing/GDW%2021-22.postman_collection.json)
[DEV Environment](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/testing/GDW2122%20-%20DEV.postman_environment.json)
[DEPLOYED Environment](https://github.com/DGrabovski/GDW2122GrabovskiHeinleinMeisenhelter/blob/main/testing/GDW2122%20-%20DEPLOYED.postman_environment.json)
## Anwendungsszenario
Paul, Peter und Lisa wohnen während des Studiums in einer Wohngemeinschaft. Um das einkaufen zu erleichtern registrieren sie sich bei unserem Dienst und legen so ihre Benutzerprofile (POST /user) mit ihren Allergien (POST /user/{userID}/allergies), Vorlieben (POST /user/{userID}/preferences) und Abneigungen (POST /user/{userID}/dislikes) an. Paul gründet eine Gruppe (POST /group) im Dienst und fügt Peter und Lisa dazu (POST /group/{groupID}/{userID}). Jetzt kann Peter im Geschäft die EAN eines Produktes in den Dienst eingeben (POST /product/{eanCode} /product?eanCode={eanCode}&groupID={groupID}) und kriegt angezeigt, ob dieses Produkt zu den Allergien, Vorlieben und Abneigungen der Gruppenmitgliedern passt. Wenn alles passt, kann er Rezepte über die eingebundene API beziehen (/recipe/{eanCode} /recipe?eanCode={eanCode}&groupID={groupID}&page={pageNumber}&random={boolean}). Die Zutaten für das Rezept, kann er dann einkaufen.

Nach dem Studium gründen Paul und Lisa eine Familie. Sie nimmt seinen Nachnamen an (PATCH user/{userID}). Peter zieht aus und nutzt den Dienst nicht weiter, er tritt aus der Gruppe aus (DELETE /user/groups/{groupID}) und löscht sein Benutzerkonto (DELETE /user/{userID}). Paul entdeckt eine neue Zutat, welche ab sofort in seinen Vorlieben zu finden ist (PATCH /user/{userID}/preferences).

## Arbeitsmatrix
Den ganzen Monat lang haben wir daran gearbeitet, den Service in Node JS zu implementieren und die Artefakte aus Phase 1 zu verbessern (Domänmodel, Anwendungslogik, Rest-Modellierung, Externer Webserver & POC). In dieser Phase haben wir einen Service entwickelt, der den Nutzen für den Benutzer demonstriert. All dies haben wir dank der API-Integration getan. Während dieses ganzen Prozesses trafen wir uns an der Universität (Bibliothek) und während der Feiertage online. Alle Aufgaben wurden in 3 Teilnehmer (je 33% des Gesamtprojekts pro Team) aufgeteilt und jeder hat seine Aufgabe bewältigt.

[package-lock.json](https://github.com/SueleymanOezel/Denissov_Bertram_Oezel_GDW_WA2223/blob/main/Code/package-lock.json)

[Main.js](https://github.com/SueleymanOezel/Denissov_Bertram_Oezel_GDW_WA2223/blob/main/Code/main.js)