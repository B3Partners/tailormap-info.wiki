**Sinds versie 4.8.0 heeft Tailormap ondersteuning voor WMTS, onderstaande informatie is alleen voor oudere versies.** zie: [[WMTS-support]]

PDOK heeft niet de TMS urls gepubliceerd (wel de WMTS), maar TMS lagen zijn wel beschikbaar in de PDOK viewer dus die kunnen we ook in Tailormap gebruiken. De volgende urls zijn beschikbaar

 - http://geodata.nationaalgeoregister.nl/tms/1.0.0/bgtachtergrond@EPSG:28992:16@png8
 - http://geodata.nationaalgeoregister.nl/tms/1.0.0/bgtstandaard@EPSG:28992:16@png8
 - http://geodata.nationaalgeoregister.nl/tms/1.0.0/bgtlijngericht@EPSG:28992:16@png8
 - http://geodata.nationaalgeoregister.nl/tms/1.0.0/bgtomtrekgericht@EPSG:28992:16@png8
 
 zie ook: http://geodata.nationaalgeoregister.nl/tms/1.0.0/
 
Gebruik de volgende parameters om deze (bgtachtergrond) in Tailormap te laden:

|     |     |
| --- | --- |
|URL van de service: |http://geodata.nationaalgeoregister.nl/tms/1.0.0/bgtachtergrond@EPSG:28992:16@png8   |
|Protocol:           |Tiled   |
|Exceptiontype:      |InImage   |
|Service name:       |bgtachtergrond   |
|Tile size:          |256   |
|Resolutions:        |3440.64,1720.32,860.16,430.08,215.04,107.52,53.76,26.88,13.44,6.72,3.36,1.68,0.84,0.42,0.21,0.105,0.0525   |
|Tiling Protocol:    |TMS   |
|Service Bounding Box:|-285401.92,22598.08,595401.92,903401.92   |
|Coordinate Reference System:|EPSG:28992   |
|Image extension     |png8   |

![screenshot](How-to-use-PDOK-BGT-layers-in-Tailormap.png)

NB. anders dan de WMTS biedt TMS geen feature info

**Naamsvermelding**

Let op! Configureer na het inladen van de service de naamsvermelding naar Kadaster op de kaartlaag onder de service.

# Gebruik B3P MapProxy

B3Partners heeft een server die WMTS met MapProxy omzet naar WMS-C en TMS. Configureer als volgt:

|     |     |
| --- | --- |
|URL van de service: |http://mapproxy.b3p.nl/tms/1.0.0/brtachtergrondkaart/EPSG28992   |
|Protocol:           |Tiled   |
|Exceptiontype:      |InImage   |
|Service name:       |brtachtergrondkaart   |
|Tile size:          |256   |
|Resolutions:        |3440.64,1720.32,860.16,430.08,215.04,107.52,53.76,26.88,13.44,6.72,3.36,1.68,0.84,0.42,0.21   |
|Tiling Protocol:    |TMS   |
|Service Bounding Box:|-285401.92,22598.08,595401.92,903401.92   |
|Coordinate Reference System:|EPSG:28992   |
|Image extension     |png8   |

| URL | Resoluties | Minimale resolutie (tile level)
| --- | --- | --- |
| http://mapproxy.b3p.nl/tms/1.0.0/brtachtergrondkaart/EPSG28992 | 3440.64 t/m 0.21 | -
| http://mapproxy.b3p.nl/tms/1.0.0/brtachtergrondkaartgrijs/EPSG28992 | 3440.64 t/m 0.21 | -
| http://mapproxy.b3p.nl/tms/1.0.0/brtachtergrondkaartpastel/EPSG28992 | 3440.64 t/m 0.21 | -
| http://mapproxy.b3p.nl/tms/1.0.0/top10nlv2/EPSG28992 | 3440.64 t/m 0.21 | 13.44 (level 8)
| http://mapproxy.b3p.nl/tms/1.0.0/opentopo/EPSG28992 | 3440.64 t/m 0.21 | 215.04 (level 4)
| http://mapproxy.b3p.nl/tms/1.0.0/opentopoachtergrondkaart/EPSG28992 | 3440.64 t/m 0.21 | 215.04 (level 4)
| http://mapproxy.b3p.nl/tms/1.0.0/bgtstandaard/EPSG28992 | 3440.64 t/m 0.0525 | 0.84 (level 12)
| http://mapproxy.b3p.nl/tms/1.0.0/bgtlijngericht/EPSG28992 | 3440.64 t/m 0.0525 | 0.84 (level 12)
| http://mapproxy.b3p.nl/tms/1.0.0/bgtachtergrond/EPSG28992 | 3440.64 t/m 0.0525 | 0.84 (level 12)
| http://mapproxy.b3p.nl/tms/1.0.0/bgtomtrekgericht/EPSG28992 | 3440.64 t/m 0.0525 | 0.84 (level 12)
| http://mapproxy.b3p.nl/tms/1.0.0/brt_bgt_combi/EPSG28992 | 3440.64 t/m 0.0525 | tot level 12 BRT, dan BGT