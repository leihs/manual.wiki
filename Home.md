# Einleitung

Leihs dient der Verwaltung von Geräte-Ausleihen und zur Erfassung des Inventars. Der Katalog des Inventars steht den Kunden auf einer Webseite zur Verfügung. Diese können nach erfolgreicher Suche eine verbindliche Reservationsanfrage tätigen, die anschliessend von den Ausleihe-Verwalter:innen genehmigt werden muss. Üblicherweise wird der bestellte Artikel danach zur Abholung am Schalter bereitgestellt.

Seit Q2 2022 ist der Reservations-Bereich von Leihs auf kleine Displays optimiert. Somit können Nutzer:innen über ihr Handy Gegenstände reservieren. Im Zuge dieser Einführung sind neue Funktionen wie das setzen von Favoriten, bestehende Reservationen erneut bestellen und Reservationen löschen. 

Erläuterungen zu den vielfältigen Funktionen von Leihs finden Sie in den Kapiteln dieser Dokumentation:

- [Suchen & Bestellen](./Suchen%20und%20Bestellen)
- [Abholen & Zurückbringen](./Abholen%20und%20Zurückbringen)
- [Genehmigen & Herausgeben](./Genehmigen%20und%20Herausgeben)
- [Inventarisieren & Verwalten](./Inventarisieren%20und%20Verwalten)
- [Admin](./Admin)

## Wichtige Begriffe

- _Gegenstand_: Ein physischer Artikel in Leihs.
- _Modell_: Jeder Gegenstand ist Instanz eines Modells. Modelle dienen der Strukturierung des Leihs-Katalogs.
- _Lizenz_: Für eine Software können ausleihbare Lizenzen erfasst werden \(vgl. Gegenstand\).
- _Software_: Ein virtueller Artikel in Leihs \(vgl. Modell\).
- _Paket_: Mehrere Gegenstände können als Paket gebündelt werden. Das Paket verhält sich ähnlich wie ein Modell und wird mit einer eigenen Inventarnummer versehen.
- _Kategorie_: Ordnet Gegenstände nach Verwendungszweck und Funktionalität.
- _Inventarnummer_: Jeder Gegenstand des Leihs-Inventars ist anhand einer Inventarnummer identifizierbar.
- _Option_: Gegenstände von ergänzender Funktionalität und geringem Wert sind als Option ohne eigene Inventarnummer registriert \(beispielsweise Adapter oder Ladegeräte\).
- _Gerätepark_: Kataloge von Modellen und Gegenständen werden als Geräteparks erfasst.
- _Gruppen_: Mithilfe von Gruppen können Kunden bevorzugt behandelt werden.

## Leihs-Startseite

Die Startseite ist in drei Bereiche unterteilt:

- _Navigationsleiste_ (oben): Mit der Suchfunktion können Sie mithilfe von Stichwörtern den gesamten Leihs-Katalog durchsuchen. "Bestellungen" führt Sie zur Übersicht über Ihre bestellten Gegenstände, "Abzuholen" zu bereits genehmigten Bestellungen. "Geräteparks" zeigt Ihnen die entsprechende Beschreibung an. Falls Sie zum Verwalten des Inventars berechtigt sind, können Sie rechts zwischen Ausleihen und Verwalten wechseln.
- _Kategorien_ (links): Klicken Sie auf eines der Kategorie-Bilder, um die zugehörigen Gegenstände anzusehen. Wenn Sie den Mauszeiger über das Dreiecksymbol einer Kategorie bewegen, können Sie direkt zu einer Subkategorie gelangen.
- _Warenkorb_ (rechts): Hier sehen Sie die von Ihnen vorgemerkten Gegenstände sowie deren Reservationszeit. Sie können Gegenstände für 30min vormerken, ohne diese definitiv zu bestellen. Klicken Sie auf "Reservation abschliessen", um zum Bestätigungsdialog Ihrer Bestellung zu gelangen.

![Screenshot](./assets/Ausleihen_Start.png)
