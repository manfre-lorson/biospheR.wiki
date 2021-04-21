# Datamanagement UBrR Rhön

## AG-Datenmanagement
Zentrale Aufgabe der länderübergreifenden Arbeitsgruppe Datenmanagement ist es, alle vorhandenen (Geo-, Monitoring-) Daten für das UNESCO-Biosphärenreservat Rhön zusammenzutragen, aufzubereiten, länderübergreifend zu vereinheitlichen und deren assoziierte Metadaten zu pflegen. Die gewonnenen Daten, Fakten und Indikatoren werden für (praxisorientierte) Forschung und Berichtserstattung verwendet, dienen aber auch als Grundlage für akteursbezogenes Projektmanagement und Bildung für nachhaltige Entwicklung.

### Aufgaben:
+ Datenstrukturierung 
   + Ordnerstruktur 
   + Dateistruktur
   + Dateiformate
+ Datenakquise
+ Datenaufbereitung
   + einheitliches Koordinatensystem: ETRS89 UTM Zone 32N (EPSG:25832)
   + Maschinenlesbarkeit
+ Datenverarbeitung 
   + Kartografie
   + Statistik
   + Automatisierung
+ Datenaustausch
  + Intern
  + Extern
+ Metadaten 
  + einheitlichen Metadaten Katalog erstellen
  + Erfassung
  + Pflege
+ Zusammenarbeit persönlich und automatisiert
---
### Kontakten des Kernteams 
Name|Verwaltungsstelle|Kommentar
---|---|---
Florian Wolf|Länderübergreifend (Thüringen)|Leitung
Doris Pokorny|Bayern| stv. Leitung
Tobias Gerlach |Bayern|
Karola Marbach|Thüringen|
Pauline Riebe|Länderübergreifend|
Jonas Thielen|Hessen|
Katharina Thümer|Hessen|



---
---
### Geodaten Organisation:
Die Organisation der Geodaten erfolgt nach der *[Inspire](https://inspire.ec.europa.eu/Themes/Data-Specifications/2892)*-Richtlinie in 3 Annexe mit den unten aufgelisteten Unterordnern<br>
Namen in Blau sind links auf Wiki-Unterseiten, mit den schon gefundenen Daten. 

**Allgemein**<br>
Wenn Rasterdaten in Kacheln (Tiles) vorliegen, gibt es in dem Ordner eine .shp Datei mit den Namen der Tiles (als Polygone). Daneben gibt es, wenn es möglich ist, ein .vrt mit.ovr vor, was es erlaubt alle Daten auf einmal im GIS zu öffnen. 

---
**Geodata**<br>
&nbsp;&nbsp;&nbsp;&nbsp; |<br>
&nbsp;&nbsp;&nbsp;&nbsp; |-- **Annex1**<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Address<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- *[Administrative_Units](https://github.com/manfre-lorson/biospheR/wiki/Annex1-Administrative_units)*<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Cadastral_parcels<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Coordinate_reference_systems<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Geographical_grid_systems<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Geograhical_names<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Hydrography<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Protected_sites<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Transport_networks<br>
&nbsp;&nbsp;&nbsp;&nbsp; |<br>
&nbsp;&nbsp;&nbsp;&nbsp; |-- **Annex2**<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- 
*[Elevation](https://github.com/manfre-lorson/biospheR/wiki/Annex2-Elevation)* <br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Geology<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- *[Land_cover](https://github.com/manfre-lorson/biospheR/wiki/Annex2-Land_cover)*<br>
&nbsp;&nbsp;&nbsp;&nbsp; |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- 
*[Orthoimagery](https://github.com/manfre-lorson/biospheR/wiki/Annex2-Orthoimagery)* <br>
&nbsp;&nbsp;&nbsp;&nbsp; |<br>
&nbsp;&nbsp;&nbsp;&nbsp; |-- **Annex3**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Agricultural_and_aquaculture_facilities<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Area_management_restriction_regulation_zones_reporting_units<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Atmospheric_conditions<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Bio-geographical_regions<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Buildings<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Energy_Resources<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Environmental_monitoring_Facilities<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Habitats_and_biotopes<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Human_health_and_safety<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Land_use<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Meteorological_geographical_features<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Mineral_Resources<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Natural_risk_zones<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Oceanographic_geographical_features<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Population_distribution_and_demography<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Production_and_industrial_facilities<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Sea_regions<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Soil<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Species_distribution<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Statistical_units<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |-- Utility_and_governmental_services<br>

---