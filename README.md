# ZonaSegura — Mapa interactivo de zonas de riesgo

Sitio estático listo para GitHub Pages. No requiere instalación, compilación ni backend.

## Publicar en GitHub Pages
1. Crea un repositorio en GitHub.
2. Sube `index.html` a la raíz del repositorio.
3. En **Settings → Pages**, selecciona **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
4. Guarda y espera a que GitHub Pages publique el sitio.

## Funciones
- Mapa interactivo basado en OpenStreetMap y Leaflet (cargados desde CDN).
- Capas circulares por nivel de riesgo y radio editable.
- Registro de zonas al hacer clic en el mapa.
- Filtros, búsqueda de lugares, geolocalización del navegador.
- Guardado local en el navegador y exportación/importación JSON.

## Importante sobre los datos
El proyecto inicia sin zonas registradas porque no incluye una base verificada de incidentes. Los niveles se asignan manualmente por quien administra el mapa y **no son alertas oficiales**. No uses esta herramienta como única fuente para decidir si un lugar es seguro. Para publicar datos reales, usa información reciente, verificable y con metodología clara.

## Requisitos de conexión
El sitio no requiere instalación, pero sí conexión a internet para cargar los mapas, Leaflet y las búsquedas externas. La ubicación requiere permiso del navegador.
