Hier befinden sich die Links zu allen (potentiell) verwendeten Datensätzen:
* Aktuelle Fallzahlen nach Bundesland vom RKI:
     - Source: https://npgeo-corona-npgeo-de.hub.arcgis.com/datasets/ef4b445a53c1406892257fe63129a8ea_0/
     - GeoJSON API: https://opendata.arcgis.com/datasets/ef4b445a53c1406892257fe63129a8ea_0.geojson
     - Zugriff auf einzelne Felder (z.B. OBJECTID_1) mit: topo.features[index].properties.OBJECTID_1
     - Verfügbare (relevante, non-geo) Felder:
        - "OBJECTID_1" = Index
        - "LAN_ew_GEN" = Name Bundesland
        - "LAN_ew_EWZ" = Einwohnerzahl
        - "Fallzahl" = Fallzahl CoViD-19
        - "Aktualisierung" = Datum der Aktualisierung im Format "2020\/12\/15 23:00:00"
        - "faelle_100000_EW" = (Komma)Zahl der Fälle /100k EW
        - "Death" = Anzahl der Todesfälle
        - "cases7_bl_per_100k" = Inzidenzwert
        - "cases7_bl" = Fälle in den letzten 7 Tagen
        - "death7_bl" = Todesfälle in den letzten 7 Tagen
    - (Auf relevantes gekürzter) Beispiel-String für Schleswig-Holstein am 16.12.2020:
> { "type": "FeatureCollection",
> "name": "BL_mit_EW_und_Faellen",
> "crs": { "type": "name", "properties": { "name": "urn:ogc:def:crs:OGC:1.3:CRS84" } },
> "features": [
> { "type": "Feature", "properties": { "OBJECTID_1": 1, "LAN_ew_AGS": "01", "LAN_ew_GEN": "Schleswig-Holstein", "LAN_ew_BEZ": "Land", "LAN_ew_EWZ": 2903773, "OBJECTID": 15, "Fallzahl": 18827, "Aktualisierung": "2020\/12\/15 23:00:00", "AGS_TXT": "01", "GlobalID": "{FC5BA936-C95C-432C-8A33-9EB2F30B660F}", "faelle_100000_EW": 648.36335347150066, "Death": 301, "cases7_bl_per_100k": 86.267073906947957, "cases7_bl": 2505, "death7_bl": 8, "cases7_bl_per_100k_txt": "86,3" }}
 
* Maßnahmen und Einschränkungen vom 2020-03-08 bis zum 2020-09-11:
     - Source: [http://dx.doi.org/10.23668/psycharchives.3486](http://dx.doi.org/10.23668/psycharchives.3486)
     - Verfügbare Felder:
        - "stateID" = Index
        - "state" = Name Bundesland
        - "Measure" = Maßnahme
        - Datum im Format yyyy-mm-dd
     - Übersicht der Maßnahmen:
| leavehome |   |   |   |
|-----------|---|---|---|
| dist      |   |   |   |
| msk       |   |   |   |
| shppng    |   |   |   |
| hcut      |   |   |   |
|           |   |   |   |
|           |   |   |   |
|           |   |   |   |
|           |   |   |   |
|           |   |   |   |
|           |   |   |   |
|           |   |   |   |
|           |   |   |   |
|           |   |   |   |

