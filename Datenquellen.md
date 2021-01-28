Hier befinden sich die Links zu allen aktuell (und früher) verwendeten Datensätzen:

***

**Gesamtverlauf der CoViD-19 Fälle in Deutschland vom RKI**:
* Dieser Datensatz beinhaltet in einer riesigen Tabelle alle jemals dem RKI gemeldeten CoViD-19 Fälle mit zahlreichen Zusatzinformationen. Dies ist ein guter Ausgangsdatensatz, auf Basis dessen so gut wie alles mögliche, die Corona-Pandemie in Deutschland betreffende berechnet werden kann.
* Allerdings möchten wir von einer _direkten Einbindung in die Website abraten_. Zum Stand Anfang 2021 ist die Tabelle über 1 Million Zeilen lang und übersteigt im JSON Format ein fast halbes Gigabyte. Wir empfehlen daher im Sinne der Website-Performance wann immer möglich eine Vorab-Berechnung der benötigten Daten - als Beispiel kann der node.js Datenparser in diesem Projekt herangezogen werden.
* Source: https://npgeo-corona-npgeo-de.hub.arcgis.com/datasets/dd4580c810204019a7b8eb3e0b329dd6_0/
* GeoJSON API: https://opendata.arcgis.com/datasets/dd4580c810204019a7b8eb3e0b329dd6_0.geojson
* Verfügbare (relevante, non-geo) Felder (mit Beispielwerten):

| Feld | Beispielwert | Kommentar |
|------|--------------|-----------|
| "IdBundesland" | 5 | Id des Bundeslands des Falles mit 1=Schleswig-Holstein bis 16=Thüringen |
| "Bundesland" | "Nordrhein-Westfalen" | Name des Bundeslandes |
| "IdLandkreis" | "05315" | Id des Landkreises des Falles in der üblichen Kodierung 1001 bis 16077=LK Altenburger Land |
| "Landkreis" | "SK Köln" | Name des Landkreises |
| "Altersgruppe" | "A80+" | Altersgruppe des Falles aus den 6 Gruppen 0-4, 5-14, 15-34, 35-59, 60-79, 80+ sowie unbekannt |
| "Altersgruppe2" | "Nicht übermittelt" | Altersgruppe des Falles aus 5-Jahresgruppen 0-4, 5-9, 10-14, ..., 75-79, 80+ sowie unbekannt |
| "Geschlecht" | "W" | Geschlecht des Falles M=männlich, W=weiblich und unbekannt |
| "AnzahlFall" | 1 | Anzahl der Fälle in der entsprechenden Gruppe |
| "AnzahlTodesfall" | 0 | Anzahl der Todesfälle in der entsprechenden Gruppe |
| "ObjectId" | 182033 | Index |
| "Meldedatum" | 1577923200000 | Datum, wann der Fall dem Gesundheitsamt bekannt geworden ist |
| "Datenstand" | "11.01.2021, 00:00 Uhr" | Datum, wann der Datensatz zuletzt aktualisiert worden ist |
| "NeuerFall" | 0 | Variable, die zeigt in welcher RKI-Publikation der Fall enthalten ist |
| "NeuerTodesfall" | -9 | Variable, die zeigt in welcher RKI-Publikation der Todesfall enthalten ist |
| "Refdatum" | 1577923200000 | Erkrankungsdatum bzw. wenn das nicht bekannt ist, das Meldedatum |
| "NeuGenesen" | 0 | Variable, die zeigt in welcher RKI-Publikation die Genesung enthalten ist |
| "AnzahlGenesen" | 1 | Anzahl der Genesenen in der entsprechenden Gruppe |
| "IstErkrankungsbeginn" | 0 | 1, wenn das Refdatum der Erkrankungsbeginn ist, 0 sonst |

* Refdatum und Meldedatum sind im RKI JSON File direkt von der Website in einem uns unbekannten Format (siehe obige Beispielwerte). Wir konnten dies lösen indem wir die CSV Variante gewählt und dann in JSON konvertiert haben.

***

**Aktuelle Fallzahlen nach Bundesland vom RKI**:
* Datensatz für die tagesaktuellen aggregierten Zahlen - nur des letzten Tages!
* Dieser wurde für die erste Version der Website verwendet, da er für den ersten Prototyp weitaus einfacher zu handhaben war. Die Website hat hierbei täglich den neuen Datensatz angefragt und in der Karte visualisiert.
* Source: https://npgeo-corona-npgeo-de.hub.arcgis.com/datasets/ef4b445a53c1406892257fe63129a8ea_0/
* GeoJSON API: https://opendata.arcgis.com/datasets/ef4b445a53c1406892257fe63129a8ea_0.geojson
* Verfügbare (relevante, non-geo) Felder:

| Feld | Erklärung |
|------|-----------|
| "OBJECTID_1" | Index |
| "LAN_ew_GEN" | Name Bundesland |
| "LAN_ew_EWZ" | Einwohnerzahl |
| "Fallzahl" | Fallzahl CoViD-19 |
| "Aktualisierung" | Datum der Aktualisierung im Format "2020\/12\/15 23:00:00" |
| "faelle_100000_EW" | (Komma)Zahl der Fälle /100k EW |
| "Death" | Anzahl der Todesfälle |
| "cases7_bl_per_100k" | Inzidenzwert |
| "cases7_bl" | Fälle in den letzten 7 Tagen |
| "death7_bl" | Todesfälle in den letzten 7 Tagen |

* (Auf relevantes gekürzter) Beispiel-String für Schleswig-Holstein am 16.12.2020:
> { "type": "FeatureCollection",
> "name": "BL_mit_EW_und_Faellen",
> "crs": { "type": "name", "properties": { "name": "urn:ogc:def:crs:OGC:1.3:CRS84" } },
> "features": [
> { "type": "Feature", "properties": { "OBJECTID_1": 1, "LAN_ew_AGS": "01", "LAN_ew_GEN": "Schleswig-Holstein", "LAN_ew_BEZ": "Land", "LAN_ew_EWZ": 2903773, "OBJECTID": 15, "Fallzahl": 18827, "Aktualisierung": "2020\/12\/15 23:00:00", "AGS_TXT": "01", "GlobalID": "{FC5BA936-C95C-432C-8A33-9EB2F30B660F}", "faelle_100000_EW": 648.36335347150066, "Death": 301, "cases7_bl_per_100k": 86.267073906947957, "cases7_bl": 2505, "death7_bl": 8, "cases7_bl_per_100k_txt": "86,3" }}

***
 
**Maßnahmen und Einschränkungen vom 2020-03-08 bis zum 2020-09-11**:
* Source: [http://dx.doi.org/10.23668/psycharchives.3486](http://dx.doi.org/10.23668/psycharchives.3486)
* Verfügbare Felder:
    - "stateID" = Index
    - "state" = Name Bundesland
    - "Measure" = Maßnahme
    - Datum im Format yyyy-mm-dd
* Übersicht der Maßnahmen:
<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky">Variable Name</th>
    <th class="tg-0pky">Full Name</th>
    <th class="tg-0pky">Explanation</th>
    <th class="tg-0pky">Categories</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky">leavehome</td>
    <td class="tg-0pky">Leave Home</td>
    <td class="tg-0pky">Prohibition to leave the apartment without sound reason.</td>
    <td class="tg-0pky">
                        ● Fully restricted (=2):There is a restriction in mobility; leaving the apartment is only allowed for sound reasons (e.g., use of medical services, shopping, accompanying persons in need of support) <br> 
                        ● Partially restricted (=1): It is allowed to leave the apartment without reason but there are restrictions about the location that is chosen <br> 
                        ● Free (=0):It is allowed to leave the apartment as long as other restrictions (see variables dist, onefriend and morefriend) are followed</td>
  </tr>
  <tr>
    <td class="tg-0pky">dist</td>
    <td class="tg-0pky">Distance</td>
    <td class="tg-0pky">Minimum distance of 1.5 m to other persons</td>
    <td class="tg-0pky">
                        ● Fully restricted (=2): There is an explicit governmental recommendation to keep distance to other people <br>
                        ● Free (=0): There is no identifiable recommendation <br>
                        (Note: Codes (0/2) were chosen to reflect the extremes, no intermediate level applicable) </td>
  </tr>
  <tr>
    <td class="tg-0pky">msk</td>
    <td class="tg-0pky">Mask-wearing</td>
    <td class="tg-0pky">Use of face masks on public transport or within shops is mandatory</td>
    <td class="tg-0pky"> 
                        ● Fully restricted (=2): Wearing a face mask is compulsory throughout public space <br>
                        ● Partially restricted(=1):Wearing face masks on public transport and in shops is compulsory <br>
                        ● Free (=0):No obligation for face mask usage</td>
  </tr>
  <tr>
    <td class="tg-0pky">shppng</td>
    <td class="tg-0pky">Shopping</td>
    <td class="tg-0pky">Closure of non-essential shops, such as bookstores, warehouses</td>
    <td class="tg-0pky"> 
                        ● Fully restricted (=2): Non-essential shops are closed <br> 
                        ● Partially restricted (=1):Closures are conditional on the size of the store or business type <br> 
                        ● Free (=0):No restrictions</td>
  </tr>
  <tr>
    <td class="tg-0pky">hcut</td>
    <td class="tg-0pky">Haircut</td>
    <td class="tg-0pky">Closure of barbershops, hairdressers and related services in the field of body care (e.g., cosmetics studio, tattoo studio)</td>
    <td class="tg-0pky">
                        ● Fully restricted (=2):Shops are closed <br> 
                        ● Partially restricted (=1):Only some services are allowed or there are strict conditions so that not all services can be applied (i.e. face-related services such as skin care, make-up) <br> 
                        ● Free (=0): No restrictions</td>
  </tr>
  <tr>
    <td class="tg-0pky">ess_shps</td>
    <td class="tg-0pky">Essential shops</td>
    <td class="tg-0pky">Closure of “essential shops" such as car and bicycle dealers, building and gardening supplies markets, pharmacies, drugstores, medical supply stores, petrol stations and banks (shops not relevant for nutrition and food)</td>
    <td class="tg-0pky">
                        ● Fully restricted (=2): Closed <br> 
                        ● Partially restricted (=1): Open only to professionals or only partial sectors open <br>
                        ● Free (=0): Open without restrictions</td>
  </tr>
  <tr>
    <td class="tg-0pky">zoo</td>
    <td class="tg-0pky">Zoo</td>
    <td class="tg-0pky">Closure of zoos and botanic gardens</td>
    <td class="tg-0pky">
                        ● Fully restricted (=2): Closed <br> 
                        ● Partially restricted (=1): Zoos are obligated to strongly limit the number of visitors per area <br> 
                        ● Free (=0): Fully open</td>
  </tr>
  <tr>
    <td class="tg-0pky">demo</td>
    <td class="tg-0pky">Political demonstrations</td>
    <td class="tg-0pky">Prohibition to politically demonstrate in public and public gatherings</td>
    <td class="tg-0pky">
                        ● Fully restricted (=2): There is a ban on public assembly <br>
                        ● Partially restricted (=1):Public assembly is allowed if conditions referring to the number of persons per area are fulfilled or if the duration is limited <br> 
                        ● Free (=0): No restriction or ban</td>
  </tr>
  <tr>
    <td class="tg-0pky">school</td>
    <td class="tg-0pky">Schools</td>
    <td class="tg-0pky">Closure of schools (including primary and secondary schools)</td>
    <td class="tg-0pky">
                        ● Fully restricted (=2): Schools are closed <br>
                        ● Partially restricted (=1):Schools are closed but butthere are exceptions for certain classes (i.e., in their final year of graduation) or for members of essential professional groups (e.g. police, fire brigade, hospital, nursing, integration assistance, utilities) <br> 
                        ● Free (=0): Schools are open</td>
  </tr>
  <tr>
    <td class="tg-0pky">church</td>
    <td class="tg-0pky">Churches</td>
    <td class="tg-0pky">Closure of churches, mosques, or synagogues</td>
    <td class="tg-0pky">
                        ● Fully restricted (=2): Churches a.o. are closed <br> 
                        ● Partially restricted (=1):There is a limitation of permitted visitors or duration <br>
                        ● Free (=0):Open without restriction</td>
  </tr>
  <tr>
    <td class="tg-0pky">onefriend</td>
    <td class="tg-0pky">Meeting up one friend</td>
    <td class="tg-0pky">Prohibition to stay in public space in the company of another person who does not belong to the same household</td>
    <td class="tg-0pky">
                        ●Fully restricted (=2): Staying in public with another person is prohibited <br>
                        ● Free (=0):It is allowed to stay in public with another person (Note: Codes (0/2) were chosen to reflect the extremes, no intermediate level applicable)</td>
  </tr>
  <tr>
    <td class="tg-0pky">morefriends</td>
    <td class="tg-0pky">Meeting up more than one friend</td>
    <td class="tg-0pky">Prohibition to stay in public space in the company of several other persons who do not belong to the samehousehold</td>
    <td class="tg-0pky">
                        ● Fully restricted (=2): It is prohibited to meet more than one person in public <br> 
                        ● Partially restricted (=1): It is allowed to meet more than one friend but there is still a restriction of the number of persons (e.g., below 5) <br> 
                        ● Free (=0): No restrictions

</td>
  </tr>
  <tr>
    <td class="tg-0pky">plygrnd</td>
    <td class="tg-0pky">Playground</td>
    <td class="tg-0pky">Prohibition to visit playgrounds</td>
    <td class="tg-0pky">
● Fully restricted (=2): It is prohibited to visit playgrounds <br> 
                        ● Partially restricted (=1): Playgrounds can be visited as long conditions hold (e.g., with regard the number of children per area)<br> 
                        ● Free (=0): It is allowed with no restrictions to visit playgrounds
</td>
  </tr>

  <tr>
    <td class="tg-0pky">daycare</td>
    <td class="tg-0pky">daycare</td>
    <td class="tg-0pky">Closure of kindergarten or daycare</td>
    <td class="tg-0pky">
                        ● Fully restricted (=2): Kindergartens are closed <br>
                        ● Partially restricted (=1):Kindergartens are closed but there are exceptions for members of essential professional groups (e.g. police, fire brigade, hospital, nursing, integration assistance, utilities) <br>
                        ● Free (=0): Kindergartens are open</td>
  </tr>
</tbody>
</table>

***

**Kaufverhalten Umsatzänderung**
* Für den Absatzindex wurden Datensätze aus den Pressemitteilungen des statistischen Bundesamtes verwendet.
* z.B.: [Pressemitteilung](https://www.destatis.de/DE/Presse/Pressemitteilungen/2020/11/PD20_460_61.html) vom 19.11.2020
* Die Daten-Reihe wurde allerdings nach November 2020 nicht mehr fortgesetzt.
* Ein Teil der Daten wird im Dashboard Deutschland fortgeführt: https://www.dashboard-deutschland.de/#/themen/wirtschaft/konsum


***

**Weitere Datensätze, die nicht (mehr) verwendet werden, aber für zukünftige oder andere Projekte relevante Anknüpfungspunkte darstellen könnten**:
* Corona Maßnahmen Europaweit https://www.ecdc.europa.eu/en/publications-data/download-data-response-measures-covid-19
* Maßnahmen Deutschlandweit https://www.psycharchives.org/handle/20.500.12034/2639.3
* GeoJSON für Karte http://opendatalab.de/projects/geojson-utilities/
* Corona-Fallzahlen daily new reported https://www.ecdc.europa.eu/en/publications-data/download-todays-data-geographic-distribution-covid-19-cases-worldwide
* Corona-Statistiken per Landkreis in Deutschland https://experience.arcgis.com/experience/478220a4c454480e823b17327b2bf1d4/page/page_1/
* 7-Tages Inzidenz nach Bundesländern https://www.rki.de/DE/Content/InfAZ/N/Neuartiges_Coronavirus/Daten/Fallzahlen_Kum_Tab.html;jsessionid=7C875B1345265630C21E865B901E9912.internet121
* Weitere Daten https://www.rki.de/DE/Content/InfAZ/N/Neuartiges_Coronavirus/nCoV.html;jsessionid=63D496FE54CA8EE4C296E26799510EFF.internet092
