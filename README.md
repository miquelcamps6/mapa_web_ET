# Mapa interactiu dels Espais Test Agraris de Catalunya

## 1. Descripció

Mapa interactiu que permet visualitzar la distribució territorial dels Espais Test Agraris de Catalunya i consultar-ne les principals característiques.

Les iniciatives es representen geogràficament mitjançant punts de colors, classificats segons la seva orientació productiva. Cada punt incorpora una fitxa informativa amb les dades principals de l'espai test.

## 2. Funcionalitats

- **Visualització territorial:** representació geogràfica dels Espais Test Agraris sobre cartografia d'OpenStreetMap.
- **Classificació per orientació productiva:** identificació de les iniciatives mitjançant un codi de colors.
- **Consulta d'informació:** finestra emergent (*popup*) amb les dades de cada espai test.
- **Filtratge per categories:** possibilitat d'activar o desactivar les diferents capes d'informació.
- **Llegenda:** identificació visual de les categories productives representades.
- **Adaptació de pantalla:** ajustament del mapa a les dimensions de la finestra del navegador.

## 3. Categories d'orientació productiva

Cada orientació productiva disposa d'un color específic:

| Orientació productiva | Color |
|---|---|
| Cabrum de carn | Vermell |
| Horta | Blau |
| Oví de llet | Lila |
| Cabrum de llet | Taronja |
| Fruiters | Verd |
| Oví i cabrum de carn | Marró |
| Cultiu de secà | Groc |
| Vinya | Rosa |
| Sense informació | Gris |

## 4. Informació disponible

En seleccionar un punt del mapa, es mostra la informació següent:

- **Nom:** nom de l'Espai Test Agrari.
- **Municipi:** municipi on s'ubica.
- **Àmbit territorial:** àmbit territorial de referència.
- **Estat:** situació actual de la iniciativa.
- **Grup d'orientació:** classificació del grup productiu.
- **Orientació productiva:** activitat productiva principal.

## 5. Estructura dels fitxers

El funcionament del mapa requereix els fitxers següents:

```text
/
├── index.html
└── espais_test.geojson
```

- `index.html`: conté el codi HTML, els estils CSS i la lògica JavaScript necessaris per generar el mapa interactiu.
- `espais_test.geojson`: conté les dades geogràfiques i els atributs dels Espais Test Agraris.

**Important:** els dos fitxers han d'estar ubicats al mateix directori perquè el mapa pugui carregar correctament les dades.

## 6. Tecnologies utilitzades

- **HTML5:** estructura del document.
- **CSS3:** estils i presentació.
- **JavaScript:** gestió de les dades i funcionalitats interactives.
- **Leaflet 1.9.4:** biblioteca de visualització cartogràfica.
- **Proj4js 2.11.0:** transformació de coordenades geogràfiques.
- **OpenStreetMap:** cartografia base.
- **GeoJSON:** format de dades geogràfiques.

## 7. Sistema de coordenades

Les dades geogràfiques del fitxer `espais_test.geojson` han d'estar expressades en el sistema de referència **ETRS89 / UTM zona 31N (EPSG:25831)**.

El codi JavaScript utilitza la biblioteca Proj4js per transformar les coordenades a **WGS84 (EPSG:4326)**, el sistema utilitzat per Leaflet per representar els punts sobre el mapa.

## 8. Càrrega i visualització

Per visualitzar correctament el mapa:

1. Descarregar o copiar els fitxers `index.html` i `espais_test.geojson` en un mateix directori.
2. Obrir el directori mitjançant un servidor web local o publicar-lo en un servidor web.
3. Accedir a `index.html` des del navegador.

**Nota:** és necessari utilitzar un servidor web per carregar correctament el fitxer GeoJSON mitjançant `fetch()`. Obrir directament l'HTML amb el protocol `file://` pot impedir la càrrega de les dades per les restriccions de seguretat del navegador.

## 9. Actualització de les dades

Per actualitzar la informació representada al mapa, cal modificar o substituir el fitxer `espais_test.geojson`, mantenint:

- El nom del fitxer: `espais_test.geojson`.
- El format de dades: GeoJSON.
- La geometria dels registres: punts (`Point`).
- El sistema de coordenades: EPSG:25831.
- Els camps d'informació utilitzats pel mapa: `Nom`, `Municipi`, `Ambit_territorial`, `Estat`, `Grup orientació` i `Orientació productiva`.

Les categories d'orientació productiva han de coincidir amb les definides al codi JavaScript perquè s'assignin correctament els colors i les capes de visualització.

## 10. Consideracions

- Cal disposar de connexió a Internet per carregar les biblioteques externes i la cartografia d'OpenStreetMap.
- Els registres sense orientació productiva s'identifiquen com a «Sense informació».
- Les categories no definides al diccionari de colors es representen en gris.
- El mapa ajusta automàticament l'enquadrament inicial a la distribució dels punts disponibles.

---

**Projecte:** Mapa interactiu dels Espais Test Agraris de Catalunya.
