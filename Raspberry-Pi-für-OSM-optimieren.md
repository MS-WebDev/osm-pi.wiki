Der Raspberry Pi hat nur begrenzte Ressourcen, welche insbesondere für den OSM-Import freigehalten bzw. optimiert werden sollten.

## Welche Raspberry Komponenten sollten für einen OSM-Import optimiert werden?
Für einen OSM-Import benötigen zwei Komponenten höchste Priorität:
+ Freier **RAM-Speicher**
+ Datenübertragungsrate der **SD-Karte**
+ Genügend SD-Kartenkapazität
+ Was ist mit der CPU Taktung?

### Freier RAM-Speicher
Während des Importvorgangs sollten parallel keine weiteren Dienste auf dem Raspberry genutzt werden, somit kann osm2pgsql den RAM ohne Verzögerung als Cache ausnutzen. Zusätzlicher CPU Speicher kann über raspi-config freigegen werden: dort kann der GPU-Speicher auf den kleinsten Wert (16MB) gesetzt werden und die CPU bekommt mehr Speicherkapazität.

### Datenübertragungsrate der SD-Karte
Hier stehen wir am Nadelöhr - der osm2pgsql-Importer kann noch so schnell arbeiten wollen, aber wenn er die verarbeiteten Daten (via RAM) nicht schnellstens auf die Platte bekommt, verzögert sich der gesamte Vorgang. Also was tun? Hier hilft nur eine kompatible SD-Karte mit einer schnellen Datenübertragungsrate. Offiziell gibt es leider keine Benchmarks oder Empfehlungen, eine normale UHC1 Class10 SD-Karte schafft lesend ~20MB/s und schreibend ~5MB/s - [Wie kann ich die SD Geschwindigkeit testen?](https://www.raspberrypi.org/forums/viewtopic.php?f=91&t=31925)

Einige Extrem SD-Karten sollen 50% mehr schaffen können - das wird von mir noch getestet!

### Genügend Speicherkapazität

### Was ist mit der CPU Taktung?