# Grafik

> Gratis ikoner og piktogrammer til GeoFA's temaer – i PNG og SVG.

GeoFA udstiller ikoner til gratis anvendelse i grafiske produkter, både trykte og digitale. Til hver facilitet findes piktogrammer i PNG og SVG, og i tre udformninger: med cirkel, med firkant og fritlagt (uden baggrund).

GeoFA og Naturstyrelsen (NST) er i tæt dialog, så piktogrammerne strømlines og gøres fælles. Piktogrammer fra NST kan kendes på den grønne farve og på navngivningen.

## Indhold

Hvert tema har sin egen mappe, opkaldt efter temaets navn og nummer i [GeoFA-specifikationen](https://confluence.kds.dk/display/GS/GeoFA-specifikation):

| Mappe | Tema |
|---|---|
| `Facilitet_punkt_5800` | Friluftsfaciliteter (punkter) – fx shelter, bålplads, toilet |
| `Facilitet_linje_5802` | Ruter og stier (linjer) |
| `Ladefacilitet_5607` | Ladefaciliteter |
| `Inventar_type_5606` | Inventar |
| `Cykelknudepunkter_5608` | Cykelknudepunkter |
| `Cykelknudepunktsstraekning_5609` / `_5202` | Cykelknudepunktsstrækninger |
| `Kort_til_cykelplanlaegning_5610` | Kort til cykelplanlægning |
| `Stationering_til_kort_til_cykelplanlaegning_5614` | Stationering til kort til cykelplanlægning |
| `Bygningsvurdering_6205` | Bygningsvurdering |
| `GeoFA_generelt` | Generelle GeoFA-ikoner |

Inde i hver temamappe ligger ikonerne sorteret efter udformning (`cirkel`, `firkant`, `fritlagt`) og format (`SVG`, `PNG`).

**Filnavne** følger mønstret `<Navn>_<tema>_<kode>`, fx `Baalhytte_5800_3091.svg`. Koden svarer til facilitetstypens kode i GeoFA (feltet `facil_ty_k`), så et ikon kan kobles direkte til data.

Mapperne med endelsen `_Piktogrammer` indeholder en ældre version af piktogrammerne fra før samarbejdet med Naturstyrelsen (NST). De er bevaret, så eksisterende systemer, der bruger dem, fortsat fungerer. Vi anbefaler kraftigt at bruge de nyeste piktogrammer, som ligger i mapperne **uden** endelsen `_Piktogrammer`.

## Sådan bruger du det

- **Til kort i QGIS, MapStore el.lign.:** brug SVG i udformningen *fritlagt* – så får du ikke en dobbelt baggrund.
- **Til tryk og skilte:** brug *cirkel* eller *firkant*.
- **Hent ét ikon:** klik dig ned til filen og vælg *Download raw file*. **Hent alle:** *Code → Download ZIP*.

## Vedligeholdelse

Vedligeholdes af GeoFA-sekretariatet i samarbejde med Naturstyrelsen. Finder du fejl eller mangler, eller har du ønsker til nye ikoner, så opret et *issue* her eller skriv til [geofa@geodanmark.dk](mailto:geofa@geodanmark.dk).

> **Bemærk til vedligeholdere:** Andre værktøjer – bl.a. GeoFA-AI-assistenten (MCP) – læser ikonerne direkte fra dette repository. Omdøb eller flyt ikke mapper og filer uden at koordinere det først.

## Licens

Ikonerne må anvendes gratis i grafiske produkter. Se [vilkår for anvendelse af GeoDanmark-data](https://www.geodanmark.dk/home/vejledninger/vilkaar-for-data-anvendelse/).

---

<sub>Del af [GeoDanmarkGeoFA](https://github.com/GeoDanmarkGeoFA) · [Om GeoFA](https://confluence.kds.dk/pages/viewpage.action?pageId=191398876)</sub>
