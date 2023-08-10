## User-Interface

Leihs hat ab Version 7 eine optimierte Darstellung für mobile Geräte und eine neue Oberfläche für Desktop-Auflösungen.

Ansicht der Applikation mit Desktop-Auflösung:
![Leihs Ausleihe Desktop-Ansicht](./assets/Ausleihen_Desktop-Ansicht.png)

Ansicht für Mobiles:
![Leihs Ausleihe Mobile-Ansicht](./assets/Ausleihen_Mobile-Ansicht.png "Leihs Ausleihe Mobile-Ansicht")

Ansicht für Tablets:
![Leihs Ausleihe Tablet-Ansicht](./assets/Ausleihen_Tablet-Ansicht.png "Leihs Ausleihe Tablet-Ansicht")


# Gegenstand suchen


## Volltextsuche

Einen spezifischen Gegenstand finden Sie am Einfachsten mithilfe der **Suchfunktion**. Sie können im Suchfeld nach Modellbezeichnung, Hersteller etc. suchen.

![Suche](./assets/Ausleihen_Suchen.png)


## Filterfunktion

Die Suchresultate können mit folgenden Filtern eingegrenzt werden:

- _Stichwort_: Filtern der Trefferliste mit Stichwörtern.
- _Verfügbarkeit_: Filtern nach Datums-Bereich und Anzahl mit Prüfung auf Verfügbarkeit.
- _Inventarparks_: Filtern in einem bestimmten Inventarpark.

![Filter](./assets/Ausleihen_Filter.png)
<img width="1477" alt="Ausleihen_Filter_Verfuegbarkeit_aktiv" src="https://github.com/leihs/manual/assets/123965725/5ffd5013-555c-45dd-a8ec-edb8d69015be">



## Suche über Kategorien

Anstatt mit Stichwörtern können Sie auch anhand von Kategorien Gegenstände suchen. Wählen Sie dazu auf der **Startseite** zuerst eine Kategorie an.

Nun können Sie links eine **Unterkategorie** wählen. Kategorien mit einem `-` Zeichen sind weitere Unterkategorien, welche tiefer in die Struktur des Katalogs navigieren. Die aktuelle gewählte Kategorie wird **hervorgehoben**.

Die übergeordneten Kategorien können mit Klick auf deren Bezeichnung direkt angesprungen werden.

![Ausleihe-Katalog Kategorien](./assets/Ausleihen_Katalog_Subkategorien.png)

## Vorlagen

Die Kategorie `Vorlagen` beinhaltet "Bestellungs"-Vorlagen, welche mehrere Gegenstände die oft zusammen bestellt werden, bereit hält.

Mit dem Button `Gegenstände bestellen` können sehr einfach alle Gegenstände, die in der Vorlage aufgeführt sind, miteinander bestellt werden. Es öffnet sich ein Modal Screen, in welchem der Zeitraum für die Ausleihe bestimmt wird.

![Ausleihe-Kategorie Vorlagen](./assets/Ausleihen_Vorlagen.png)








# Gegenstand bestellen

Ein Gegenstand kann auf der Detailseite mit dem Button `Hinzufügen` dem Warenkorb hinzugefügt werden. 

<img width="1230" alt="Ausleihen_Gegenstand_hinzufuegen" src="https://github.com/leihs/manual/assets/123965725/0e5b3b59-5a65-4ba1-9091-fb35418f3da9">



Beim Klick öffnet sich ein Modal Screen, in welchem ein Kalender die **Verfügbarkeit** des gewünschten Gegenstands anzeigt. 

![Gegenstand hinzufügen](./assets/Ausleihen_Gegenstand_ausleihen.png)

Mit Klick auf ein Tag wird das Startdatum der Ausleihe bestimmt. Mit der Auswahl eines weiteren Tages wird die Zeitspanner der Ausleihe festgelegt.

Tage, an denen der Gegenstand oder die definierte Menge nicht verfügbar ist, werden ${\color{red}Rot}$ markiert.

Tage, an denen die Gegenstände in genügender Menge verfügbar sind, werden ${\color{blue}Blau}$ gekennzeichnet.

Mit der Option **Verfügbarkeit im Kalender anzeigen** wird pro Tag die verfügbare Menge des Gegenstandes eingeblendet.

Mit Klick auf Button `Hinzufügen` wird der Gegenstand mit der definierten Menge für die gewählte Zeitspanne im Warenkorb vorgemerkt. Wenn der Button inaktiv bleibt, ist die generelle Verfügbarkeit nicht gegeben oder die maximale Ausleihdauer überschritten worden.

Der Warenkorb rechts oben in der Navigationsleiste zeigt nun die Anzahl Gegenstände im Warenkob an.



# Bestellung abschliessen

Um die Bestellung abzuschliessen, kann der Warenkorb über Klick auf das Warenkorb-Icon rechts in der Navigationsleiste erreicht werden.

Die Gegenstände im Warenkorb sind nur für eine bestimmte Zeit reserviert. Diese Zeit lässt sich in der Leihs-Instanz global definieren. Wird mehr Zeit bei der Bestellung benötigt, kann mit Klick auf Button `Zeitlimit zurückstellen` der Timer auf das Standard-Zeitlimit zurückgestellt werden.


![Warenkorb-Ansicht](./assets/Ausleihen_Warenkorb.png)

Die Ausleihdauer oder Menge der Gegenstände im Warenkob kann geändert werden. Mit Klick auf den Gegenstand öffnet sich der Modal Screen, in welchem die Menge und Dauer geändert werden kann. Die Verfügbarkeit wird hierbei wiederum geprüft.

Wenn der Warenkorb wie gewüscht befüllt ist, kann die Bestellung abgeschlossen werden. Dies wird mit Klick auf Button `Bestellung abschicken` erreicht. Dabei öffnet sich ein Modal Screen in welchem der Bestellung ein `Titel` und ein `Zweck` erfasst werden muss. Bedenken Sie dabei, dass dieser für die Genehmigung Ihrer Ausleihe ausschlaggebend ist. Die Bestellung wird nun von der Ausleihe einer **Überprüfung** unterzogen, bevor diese genehmigt bzw. abgelehnt wird. Die ausleihende Person wird per E-Mail darüber informiert.


![Zweck der Bestellung bestimmen](./assets/Ausleihen_Bestellung_abschicken.png)


Sollen alle Gegenstände im Warenkorb entfernt werden, kann der Button `Warenkob löschen` gewählt werden.



# Übersicht Bestellungen

Bestellungen in den verschiedenen Stati können in der Navigationsleiste in `Bestellungen` eingesehen werden.

Achtung: getätigte Bestellungen können nicht storniert werden! Falls eine Bestellung nicht genehmigt wurde, wird Sie automatisch aus der Liste offener Bestellungen entfernt.


![Übersicht Bestellungen](./assets/Ausleihen_Bestellungen.png)


Mit Klick auf die Zeile einer Bestellung können die Details eingesehen werden. Ebenfalls zugänglich ist der Download des Vertrag dieser Bestellung.

Wenn dieselbe Bestellung für einen anderen Zeitraum wiederholt werden möchte, kann dies mittels Klick auf Button `Bestellung wiederholen` erreicht werden. Dabei öffnet sich der Modal Screen, in welchem der Zeitraum der neuen Bestellung definiert wird. Nach Abschluss werden alle Gegenstände in den Warenkorb gelegt. Die neue Bestellung wird wie gehabt im Warenkob abgeschlossen.

![Übersicht Bestellungen](./assets/Ausleihen_Bestellung_detail.png)





# Favoriten

In den Favoriten können Gegenstände die oft bestellt werden, verwaltet werden werden. Die Gegenstände können über den Katalog auf der Detailseite mit Button `Zu Favoriten hinzufügen` hinzugefügt werden. Ist der Gegenstand bereits in den Favoriten vorhanden, kann dieser mit Button `Von Favoriten entfernen` wieder aus den Favoriten gelöscht werden.

![Favoriten](./assets/Ausleihen_Favoriten.png)

![Favoriten hinzufügen](./assets/Ausleihen_Favoriten_hinzufuegen.png)




