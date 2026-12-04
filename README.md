# Mapa interactiu dels Espais Test Agraris

Mapa web interactiu dels Espais Test Agraris de Catalunya. La visualització mostra la ubicació de cada espai, el municipi, l'estat i l'orientació productiva mitjançant marcadors personalitzats sobre un mapa base seleccionable.

## Visualització

- [Mapa publicat](https://miquelcamps6.github.io/mapa_web_ET/)
- [Vista d'incrustació](codi_html.html)

## Funcionalitats

- Mapa inicial centrat a Catalunya.
- Canvi entre els mapes base OpenStreetMap i ICGC.
- Reprojectació de coordenades EPSG:25831 a EPSG:4326.
- Marcadors diferenciats segons el grup d'orientació:
  - **Ramader:** icona de cabra.
  - **Agrícola i altres grups:** icona d'horta.
- Finestra emergent amb el nom, municipi, estat i orientació productiva de cada espai.

## Estructura del projecte

| Fitxer | Descripció |
|---|---|
| `index.html` | Aplicació web del mapa interactiu |
| `espais_test.geojson` | Dades geogràfiques i atributs dels espais |
| `icona_cabra.svg` | Icona dels espais ramaders |
| `icona_cercles_verticals.svg` | Icona dels espais agrícoles |
| `icona_semicercles.svg` | Icona auxiliar disponible |
| `icona-diagonals+horitzontals.svg` | Icona auxiliar disponible |
| `codi_html.html` | Exemple d'incrustació del mapa amb un `iframe` |
| `espais_test.qmd` | Metadades QGIS associades a les dades |

## Format de les dades

El fitxer `espais_test.geojson` és una `FeatureCollection` en el sistema de referència EPSG:25831. Cada element puntual conté informació com ara:

- `Nom`
- `Municipi`
- `Ambit_territorial`
- `Estat`
- `Grup orientació`
- `Orientació productiva`
- `ID`

Quan les coordenades o els atributs es modifiquin, cal conservar els noms de les propietats que utilitza `index.html`.

## Execució local

Com que l'aplicació carrega el fitxer GeoJSON mitjançant `fetch`, cal servir els fitxers amb un servidor HTTP local i no obrir `index.html` directament amb `file://`.

Amb Python:

```bash
python -m http.server 8000
```

Després, obriu <http://localhost:8000/> al navegador.

També podeu utilitzar l'execució amb Live Server o una altra extensió de servidor web estàtic.

## Publicació

Aquest projecte està preparat per publicar-se mitjançant GitHub Pages des de l'arrel del repositori. Després de la publicació, actualitzeu la URL del mapa a `codi_html.html` si el nom de l'usuari o del repositori canvia.

## Dependències

Les següents biblioteques es carreguen des de CDN:

- [Leaflet 1.9.4](https://leafletjs.com/)
- [Proj4js 2.11.0](https://github.com/proj4js/proj4js)
- Mapes base d'[OpenStreetMap](https://www.openstreetmap.org/) i de l'[Institut Cartogràfic i Geològic de Catalunya](https://www.icgc.cat/)

