### Welche Raspberry Komponenten sollten für einen OSM-Import optimiert werden?
Der Raspberry Pi hat nur begrenzte Ressourcen, welche insbesondere für den OSM-Import freigehalten bzw. optimiert werden sollten.

Für einen OSM-Import benötigen zwei Komponenten höchste Priorität:
+ Freier **RAM-Speicher**
+ Datenübertragungsrate der **SD-Karte**
+ Genügend SD-Kartenkapazität
+ Was ist mit der CPU Taktung?

#### Freier RAM-Speicher
Während des Importvorgangs sollten parallel keine weiteren Dienste auf dem Raspberry genutzt werden, somit kann osm2pgsql den RAM ohne Verzögerung als Cache ausnutzen. Zusätzlicher CPU Speicher kann über raspi-config freigegen werden: dort kann der GPU-Speicher auf den kleinsten Wert (16MB) gesetzt werden und die CPU bekommt automatisch mehr Speicherkapazität.

#### Datenübertragungsrate der SD-Karte
Hier stehen wir am Nadelöhr - der osm2pgsql-Importer kann noch so schnell arbeiten wollen, aber wenn er die verarbeiteten Daten (via RAM) nicht schnellstens auf die Platte bekommt, verzögert sich der gesamte Vorgang. Also was tun? Hier hilft nur eine kompatible SD-Karte mit einer schnellen Datenübertragungsrate. Offiziell gibt es leider keine Benchmarks oder Empfehlungen, eine normale UHC1 Class10 SD-Karte schafft lesend ~20MB/s und schreibend ~5MB/s - [Wie kann ich die SD Geschwindigkeit testen?](https://www.raspberrypi.org/forums/viewtopic.php?f=91&t=31925)

Einige Extrem SD-Karten sollen 50% mehr schaffen können - das wird von mir noch getestet!

#### Genügend Speicherkapazität
OSM-Extrakte welche importiert werden wollen können sehr (sehr) viel Datenspeicher in Anspruch nehmen, zum einen hat das Rohextrakt (*.osm, *.osm.pbf, etc.) schon eine gewisse Datengröße aus der jedoch, nach dem Import, eine viel größere Datenmenge entsteht - hinzu kommt noch die Datenmenge welche während des Import-Vorgangs entsteht. Eure SD-Karte sollte minimum 16GB groß sein, um wenigstens kleinere Imports ausführen zu können. Ich empfehle jedoch SD-Karten ab einer Größe von 32GB - beim Kauf ist auf die Kompatibilität zu achten. Entweder diese [Liste](http://elinux.org/RPi_SD_cards) oder die Rezessionen eures Lieblingsshops durchstöbern.

#### Was ist mit der CPU Taktung?
Da, wie oben schon beschrieben, das Nadelöhr bei der Übertragungsgeschwindigkeit liegt hat die CPU genügend Zeit für alle Verarbeitungsprozesse. Während meinen Tests gab es hier keine Schwierigkeiten - man sollte ab der Raspberry Pi 2 Version nur darauf achten, dass osm2pgsql alle vier CPU Kerne zur Verarbeitung nutzt.
