# EP 01

## Wo Berlin ungleich ist: Sozialstruktur nach Planungsräumen

Thematische Karte der sozialen Lage in Berlin, erstellt mit QGIS. Die Statusklasse (hoch, mittel, niedrig, sehr niedrig) wird nur auf bebauten Wohnflächen gezeigt, Wälder, Seen und Freiflächen bleiben grau.

Daten
Planungsräume mit Statusklasse: Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen, Monitoring Soziale Stadtentwicklung Berlin (2025)
Wohnflächen: OpenStreetMap, per QGIS-Plugin QuickOSM geladen (landuse=residential) , Abruf am 18.10.26
KBS: EPSG:25833

Methode (QGIS)
Wohnflächen mit QuickOSM laden (nur Polygone)
Layer ins KBS EPSG:25833 bringen, falls nötig
Geometrien reparieren (Wohnflächen und Planungsräume)
Verschneiden: Wohnflächen mit Planungsräumen, damit jede Fläche den Status ihres Planungsraums erhält
Berlin-Umriss per Auflösen der Planungsräume erzeugen, grau färben, ganz unten platzieren
Verschneidung kategorisiert nach der Statusspalte einfärben, ohne Kontur
Drucklayout mit Titel, Legende, Maßstabsleiste, Fußnote und Impressum, Export mit 300 dpi
Reflexion

Gelungen: Die Beschränkung auf Wohnflächen macht die Karte deutlich lesbarer als eine flächendeckende Einfärbung.

Schwierigkeiten: Der erste QuickOSM-Download schlug fehl, ein erneuter Versuch funktionierte. Ungültige Geometrien mussten vor dem Verschneiden repariert werden. Nach dem Verschneiden hatte die Statusspalte teils einen neuen Namen, die Symbologie musste neu zugewiesen werden.

Quellen
Senatsverwaltung für Stadtentwicklung, Bauen und Wohnen Berlin
© OpenStreetMap-Mitwirkende (ODbL)
Autor: Victor Mazurov

<img width="3507" height="2480" alt="karte_berlin" src="https://github.com/user-attachments/assets/1009f7f1-bd44-41a9-8ada-97b06b70900f" />



## Reflexion: Objektiv betrachtet?

Für diese Aufgabe sollte ich in QGIS eine Karte der Berliner Planungsräume (2019) nachbauen, die vier Darstellungen derselben Bevölkerungsdaten nebeneinander zeigt: die absolute Einwohnerzahl nach Jenks und die Bevölkerungsdichte nach Jenks, Quantilen und gleichen Intervallen. Dazu kamen eine eigene Farbrampe und zwei Maßstäbe.

Die meiste Zeit hat nicht die Karte gekostet, sondern die Daten. Beim Verknüpfen der Excel-Tabelle mit dem Shapefile war bei der Hälfte der Planungsräume NULL eingetragen. Der Grund war, dass Excel bei den Schlüsseln die führende Null abgeschnitten hatte (1011101 statt 01011101). Das habe ich mit einem virtuellen Feld und lpad() angeglichen. Außerdem hatte ich erstmal zu viele Klassen gewählt und bekam dadurch Unmengen an Klassen.

Inhaltlich zeigt der Vergleich, wie stark Bezugsgröße und Klassifizierung den Eindruck bestimmen. Die absolute Einwohnerzahl täuscht, weil große Randräume dunkel erscheinen, obwohl sie dünn besiedelt sind. Erst die Dichte (Einwohner/km²) zeigt die hohe Verdichtung der Innenstadt. Auch die Klassifizierung verändert das Bild: Bei gleichen Intervallen fallen die meisten Räume in die untersten Klassen, die Karte wirkt hell. Bei Quantilen erscheinen weite Teile Berlins dunkel, weil schon Werte ab etwa 15.400 Einwohner/km² zur obersten Klasse zählen. Dieselben Daten erzeugen also unterschiedliche Aussagen, das Fragezeichen im Titel ist deshalb berechtigt.

Quellen
© OpenStreetMap-Mitwirkende (ODbL)
Geoportal Berlin
Autor: Victor Mazurov

<img width="3519" height="2480" alt="Berlin_lor_drucklayout" src="https://github.com/user-attachments/assets/e2eb2c85-0afd-412d-b057-c17cb96f377e" />

# EP 02
## Georeferenzierung & Digitalisierung

In diesem Projekt habe ich mit QGIS den historischen Stadtplan von Berlin aus dem Jahr 1833 bearbeitet. Die Aufgabe bestand aus zwei Teilen: Ich sollte die Fläche der Stadt innerhalb der Stadtmauer bestimmen und für die Objektkategorie „Kirche“ ein eigenes Datenbankschema entwerfen, mit dem ich mehrere Kirchen als Punkte digitalisiere.

Zuerst habe ich den eingescannten Plan mit 9 Passpunkten georeferenziert. Danach habe ich das Stadtgebiet anhand der roten Grenzlinie auf dem Plan eingegrenzt und dieses Gebiet als Polygon digitalisiert. Sie beträgt etwa 13,65 km². Für die 5 ausgewählten Kirchen habe ich ein Shapefile-Layer mit sieben Feldern angelegt, darunter der heutige und frühere Name, der heutige Stadtteil, Konfession, Baujahr, die heutige Nutzung und ob es noch erhalten ist.

<img width="1622" height="836" alt="AdobeExpressPhotos_65b806c16e304f7aa4e486f7a9db1ebd_CopyEdited" src="https://github.com/user-attachments/assets/4ddb6504-c3dd-44ea-ae85-efe144b918c5" />

Die Georeferenzierung ermöglicht es, historische Karten in ein modernes GIS einzupassen und mit aktuellen Satellitenbildern zu vergleichen. Sie ist aber mit viel Handarbeit verbunden, und die Genauigkeit hängt von der Anzahl und gleichmäßigen Verteilung der Passpunkte ab. Bei so alten Karten ist es außerdem schwierig, geeignete Punkte zu finden, weil Kriegszerstörungen und der Umbau der Stadt viele Gebäude verändert haben.

Quellen
Berlin (1833), David Rumsey Map Collection (Historische Berlin-Karte) 
Google Satellite (Zur Bestimmung der Passpunkte)
Autor: Victor Mazurov

# EP 03
## Standortanalyse: Wo könnte in Berlin neuer Wohnraum entstehen?

Fragestellung: Ich wollte herausfinden, welche unbebauten Flächen in Berlin sich für Wohnungsbau eignen könnten.

Vorgehen: Als Grundlage habe ich Freiflächen aus OpenStreetMap genommen (Brachflächen, Rohbauland, Wiesen, Acker, Rasen) und dann Schritt für Schritt Flächen aussortiert: Parks, Natur- und Landschaftsschutzgebiete und alles, was zu nah an Autobahnen (mind. 200 m Abstand) und Hauptstraßen (mind. 100 m Abstand) liegt. Übrig geblieben sind nur Flächen, die höchstens 500 m von einer Haltestelle (Bahn oder Bus) entfernt sind und mindestens 1 ha groß sind.

Karte: Weil die Flächen auf einer Karte von ganz Berlin kaum zu erkennen waren, habe ich eine Übersichtskarte mit drei Detailausschnitten gebaut, in denen sich die Ergebnisse häufen. Die Übersichtskarten enthalten Berlin-Süd, Berlin-Nordost und Berlin-Nordwest. 

Was mir aufgefallen ist: Die meisten geeigneten Flächen liegen am Stadtrand. Im dicht bebauten Zentrum bleibt fast nichts übrig. Das passt zu dem, was man erwarten würde, denn dort gibt es kaum freie Flächen. Wichtige Ausnahmen von Standorten die nah an der Innenstadt sind, wären der ehemalige Flughafen Tempelhof und Tegel, wo aufgrund der derzeitigen Freiflächen dies möglich ist.

Einschränkungen:

OSM ist nicht überall vollständig, und manche Flächen sind grob eingezeichnet. Deshalb sind einzelne Ergebnisse vermutlich keine echten Baugrundstücke.
Um schmale Streifen entlang von Straßen loszuwerden, habe ich alle Flächen um 20 m verkleinert. Dadurch sind die Flächen kleiner dargestellt, als sie in Wirklichkeit sind, und der Größenfilter wirkt etwas strenger.
Die Abstände (100m, 200 m, 500 m) sind eigene Annahmen. Mit anderen Werten sähe das Ergebnis anders aus.
Nicht berücksichtigt habe ich zum Beispiel Eigentumsverhältnisse, Baurecht oder Bodenrichtwerte.

Quellen: © OpenStreetMap-Mitwirkende (ODbL), Geoportal Berlin (Landesgrenze, Schutzgebiete), Koordinatensystem ETRS89 / UTM 33N (EPSG:25833).
Autor: Victor Mazurov

<img width="3507" height="2480" alt="wohnstandorte_bild" src="https://github.com/user-attachments/assets/2c632830-2ea8-4791-8c3a-f8b9aa45142e" />


Ergänzug der Karte durch das Kriterium "Mittlere Neigung höchstens 3°":
Hierbei wurde die Zonenstatistik genutzt, um den Mittelwert bzw. den Durchschnittswert aller im Polygon liegenden Pixel zu berechnen. Ein Gebiet kann also steile Stellen (z. B. 7°) enthalten, solange der Rest der Fläche so flach ist, dass der Gesamtdurchschnitt bei höchstens 3° liegt. Da Berlin meist eben ist, entfällt mit der dem Kriterium der mittleren Hangneigung bloß eine Fläche (in Berlin-Mahlsdorf).

<img width="3507" height="2480" alt="wohnstandorte_berlin2" src="https://github.com/user-attachments/assets/7c292962-febf-4ff0-8ed9-fd85a9a8e2ca" />

Ergänzung der Karte durch das Kriterium "Maximale Hangneigung von 1%":
Hierbei wurde der Rasterrechner benutzt: Man hat zunächst nur ein Rasterbild mit den Werten 1 (trifft zu, ≤ 1 %) und 0 (trifft nicht zu, > 1 %). Man prüft dabei jedes Rasterpixel für sich. Um damit weiterzuarbeiten (z. B. um die Flächengröße zu berechnen oder es mit anderen Vektorlayern zu verschneiden), muss man es erst in einen Vektorlayer umwandeln.
Das Ergebnis war dann, dass im Vergleich zur Karte ohne dem Hangkriterium, mehr Flächen entfielen. Dies hat damit zu tun, dass mit 1% Hangneigung die angeforderten Flächen relativ eben sein müssen und keine steilere Neigung als 1% innerhalb der Fläche sein sollte.

<img width="3507" height="2480" alt="wohnstandorte_hang" src="https://github.com/user-attachments/assets/af351291-43c9-49a4-b4a5-82685d3b9e6d" />
