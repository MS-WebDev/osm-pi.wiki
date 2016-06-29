Hier dokumentiere ich einige Geschwindigkeitstests, gemessen wird nur die reine Verarbeitungszeit (overall) von osm2pgsql. Vor jedem Test wird der Raspberry Pi rebootet und ausschließlich über die Konsole betrieben - der Desktop-Mode ist deaktiviert.

### Österreich ([austria-latest.osm.pbf](http://download.geofabrik.de/europe/austria.html))

1. ~9h
  * Raspberry Pi 3 Model B
  * SD-Karte: Transcend TS16GUSDCU1 Class 10 Premium microSDHC 16GB UHS-I
  * osm2pgsql -U postgres -c -s -l -C 512 --drop --unlogged --number-processes 4 --hstore -S xy.style -d gis austria.osm'