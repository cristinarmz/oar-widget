# Inquietar Homepage — Plantillas Elementor Pro

Conversión del diseño de Claude Design ("Inquietar Homepage") a JSON importable en Elementor Pro (Theme Builder). Se generaron 3 archivos independientes:

- `header.json` — tipo `header`: barra superior de idiomas + header sticky con logo y navegación.
- `page-home.json` — tipo `page`: hero con banner del podcast, mosaico de imágenes destacadas, sección "Nosotros" (4 pilares) y CTA del podcast.
- `footer.json` — tipo `footer`: logo + descripción, redes sociales y barra inferior de copyright.

## Cómo importar

1. En WordPress: **Plantillas → Saved Templates → Import Templates**.
2. Sube cada `.json` (uno por uno). Elementor los reconocerá según su campo `type` (header/page/footer).
3. Para `header.json` y `footer.json`: asígnalos como condición de visualización (Display Conditions) en **Plantillas → Theme Builder** (p. ej. "Entire Site").
4. Para `page-home.json`: crea o edita la página de inicio con Elementor y usa **Insertar plantilla** para volcar el contenido, o impórtalo como plantilla de página y aplícala.

## Notas y ajustes pendientes

- **Menú de navegación**: los enlaces del header (Nosotros, Inquietos, Dialoguemos, Recursos, Contáctanos) están como widgets de texto/heading individuales, no como el widget nativo **Nav Menu** de Elementor Pro (que requiere un menú de WordPress ya creado). Se recomienda sustituirlos por el widget "Nav Menu" enlazado a un menú real para obtener el toggle móvil automático.
- **Punto de quiebre**: el diseño original colapsa a menú móvil en 1180px; Elementor usa por defecto breakpoints de Tablet (1024px) y Mobile (768px). Se aproximó ocultando la navegación en tablet/mobile y mostrando el botón hamburguesa solo ahí — ajusta los breakpoints personalizados de Elementor Pro si quieres el corte exacto en 1180px.
- **Logo e ícono del micrófono**: se insertaron como widgets **HTML** con el SVG original embebido (incluye la animación de pulso del micrófono), ya que son gráficos vectoriales personalizados sin equivalente directo en un widget nativo.
- **Imágenes**: todas las imágenes (mosaico de "Lectio Divina", íconos de los 4 pilares, logo OAR del footer) están como placeholders de `placehold.co` con el texto descriptivo de cada slot original. Reemplázalas por las imágenes reales desde la Biblioteca de medios de WordPress.
- **Tipografía**: se usó `Poppins` en todos los widgets de texto, igual que el diseño original (cargada vía Google Fonts). Verifica que el tema/Elementor tenga la fuente disponible o agrégala en **Elementor → Configuración → Estilo → Fuentes adicionales**.
- **Colores usados**: `#3bb0ba` (teal principal), `#0b7d8c` / `#0a6a77` (teal oscuro/hover), `#1e2427` (footer), `#222` (texto oscuro), `#5c5c5c` / `#8d989d` / `#cfd6d9` (grises de texto).
