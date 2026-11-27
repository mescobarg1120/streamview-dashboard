# StreamView Analytics · Dashboard en Power BI

Dashboard interactivo para el Directorio y las gerencias de Adquisición y Marketing de StreamView. Ayuda a decidir **qué contenido adquirir y qué promocionar** a partir de un catálogo de 31.991 títulos (16.000 películas y 15.991 series, estrenos 2010–2025).

Trabajo de la asignatura ADY1104 Visualización de Datos (Duoc UC), docente Pablo Espinoza.
Integrantes: Christian Tapia, Claudio Iribarne, Diego Cortés y Mario Escobar.

## Estructura

| Carpeta | Contenido |
|---|---|
| `data/` | Los dos CSV originales de TMDB (películas y series), sin modificar. |
| `dashboard/` | `StreamView_Dashboard_EV2.pbix` (el dashboard, incluye los datos) y el mismo informe como proyecto de texto (`StreamView.pbip`, `StreamView.Report/`, `StreamView.SemanticModel/`). |
| `images/` | Captura de cada una de las 5 páginas del dashboard. |
| `docs/` | Informe ejecutivo (PDF y Word), presentación (PowerPoint) y documentación técnica del dashboard. `anteriores/` guarda los informes de la evaluación anterior. |
| `notebooks/`, `src/` | Vacías a propósito: no hay scripts externos. La limpieza (Power Query) y las medidas (DAX) están dentro del modelo de Power BI. |

## Cómo abrirlo

1. Abre `dashboard/StreamView_Dashboard_EV2.pbix` con Power BI Desktop. Los datos ya vienen incluidos, así que no hace falta configurar nada para verlo.
2. Para **actualizar los datos** desde los CSV: *Transformar datos → Editar parámetros*, cambia `RutaDatos` por la ruta de tu carpeta `data\` (con `\` al final) y presiona *Actualizar*.
3. Para versionar cambios en texto, abre `dashboard/StreamView.pbip`.

## Las cinco páginas

1. **Resumen Ejecutivo** (Directorio y Gerencia General): composición y evolución del catálogo.
2. **Análisis del Catálogo** (Contenidos y Producto): géneros, idiomas y talentos.
3. **Popularidad y Valoración** (Contenidos y Marketing): qué destaca y por qué.
4. **Rentabilidad de Películas** (Directorio y Adquisición): presupuesto, ingresos y ROI.
5. **Estrategia y Marketing** (Marketing y Adquisición): géneros, mercados y títulos a promocionar.

Todas comparten estructura: pregunta guía, navegador, segmentadores sincronizados, KPIs, gráficos y pie de alcance.

## Limitaciones a tener en cuenta

- Los datos no traen clasificación por edad (`rating` duplica `vote_average`).
- El extracto trae 1.000 películas y 1.000 series por año: el volumen anual no mide crecimiento real.
- Solo el 22% de las películas (3.492 de 16.000) tiene presupuesto e ingresos válidos; las series no tienen.
- La popularidad es un índice relativo de TMDB, no reproducciones.

Más detalle en `docs/StreamView_Informe_Ejecutivo.pdf` y `docs/Documentacion_Dashboard.md`.

## Datos

Fuente: TMDB, extracto entregado en el curso. Los CSV se incluyen solo con fines académicos.
