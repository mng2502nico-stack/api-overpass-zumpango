# Zumpango — Paradas de autobús (Overpass API) + mapa interactivo

## ¿Qué hace este proyecto?
Ejercicio reproducible para demostrar extracción de datos geográficos vía **API**, limpieza básica y visualización para apoyar análisis territorial.

- **Fuente de datos:** OpenStreetMap usando **Overpass API**
- **Salida principal:** mapa interactivo en HTML con puntos de paradas

## Output rápido
- Mapa interactivo: `outputs/mapa_paradas_zumpango.html`
- Datos en GeoJSON: `data_processed/bus_stops_zumpango.geojson`
- Notebook reproducible: `notebooks/01_overpass_bus_stops.ipynb`
![Vista previa del mapa](outputs/preview.png)


## Metodología (resumen)
1. Consulta a Overpass API para obtener `highway=bus_stop` dentro de Zumpango.
2. Conversión de respuesta JSON → tabla (pandas).
3. Conversión tabla → puntos geográficos (GeoPandas).
4. Exportación a GeoJSON.
5. Creación de mapa interactivo (Folium) y guardado como HTML.

## Cómo ejecutar
### Requisitos
Conda (Miniconda/Anaconda) y el ambiente con librerías geoespaciales.

### Pasos
1. Activar ambiente:
   ```bash
   conda activate api_portfolio